---
description: Reference for GEMS expression syntax — operators, variables, parameters, port fields, linearity conditions, and time and scenario indexing mechanisms.
---

# GEMS Syntax

[GEMS](../index.md) includes an **Expression Syntax** that allows users to write equations for optimization problems in a clear, math-like syntax within specific configuration files. This syntax is independent of any programming code – model equations are specified as human-readable text, which [GEMS](../index.md) interprets to build the mathematical optimization problem.

This section provides a description of the supported operators, linearity condition, the usage of parameters, variables, and ports in expressions, and the mechanisms for time and scenario indexing and aggregation.

## Basic Operators

Basic operators can be divided into two groups:

- **Arithmetic Operators**
- **Comparison Operators**

### Arithmetic Operators

Mathematical expressions use standard arithmetic notation. The following binary arithmetic operators are supported:

| Operator | Example |
|------|--------------------------|
| Addition| ```generation + storage``` |
| Subtraction | ```generation - load``` |
| Multiplication | ```generation * generation_cost``` |
| Division |  ```generation / 2``` |

These operate with conventional precedence (multiplication and division bind tighter than addition and subtraction). Parentheses (…) can be used to group parts of an expression to improve readability or to override the normal order of operations.

### Comparison Operators

Comparison operators are used to form constraints (equations or inequalities).

| Operator | Description | Example|
|------|--------------------------| ---------------|
| `=`| Used in constraint definitions to enforce equality  | `expression_1 = expression_2` |
| `<=` | Used in constraints to require `LHS ≤ RHS` |`expression_1 <= expression_2`|
| `>=` | Used in constraints to require `LHS ≥ RHS` | `expression_1 >= expression_2`|

**Important:** Comparison operators are only allowed in constraint expressions (not in general arithmetic expressions), with one exception: in [`extra-outputs`](input-files/library.md#extra-output), a comparison operator evaluates to a boolean (`0`/`1`) instead of forming a constraint — e.g. `unsupplied_energy >= 0.000001` to flag loss of load. Each constraint expression must contain exactly one comparison operator (`=`, `<=`, or `>=`)
 dividing the expression into a left-hand side (LHS) and right-hand side (RHS). Chained comparisons (e.g. `A <= B <= C`) are not permitted; if needed, break them into separate constraints.

[**GEMS framework**](../index.md) **Mathematical Expression Syntax** does not support certain operations common in programming or math notation. For example, non-linear functions (log, sin, etc.) are not part of the expression syntax. If a mathematical relationship is non-linear, it must be linearized or reformulated.

---

## Numeric Constants (Literals)

Numeric constants can be used anywhere in an expression. Literals may be written as integers or floats (use . for a decimal point). For example, all of the following are valid constants: `42`, `0.5`, `3.14`, `100.0`.

**Example:**

```yaml
expression: 3 * 66.32 - 5 / 3.14
```

## Parameters

Parameters represent fixed input data values that can be referenced by their `id` as a symbol to include its value in expressions. For example:

```yaml
expression: 3 * parameter_1 + 6.345 / parameter_2
```

This would use the numeric value of `parameter_1` and `parameter_2` as provided in the system input data.

Parameters can be time-dependent (having a separate value for each time step of the simulation horizon) or scenario-dependent (having different values under different scenario cases), or both. If a parameter is time-dependent, think of it as a series $p(t)$ over time; if scenario-dependent, as $p(s)$ varying by scenario; it can even be $p(t,s)$ if varying across both dimensions. See [Time Operators and Indexing](#time-operators-and-indexing) and [Scenario Operator](#scenario-operator) for how to write expressions involving such parameters.

Parameters can be used freely in arithmetic operations. Since parameters are constants from the solver’s perspective (their values are fixed input), they may appear in linear or non-linear positions without violating linearity rules. For instance, multiplying two parameters or dividing by a parameter is allowed. However, dividing by a parameter that could be zero should be avoided, as this would create an undefined expression in some cases.

## Variables

Variables correspond to the decision variables of an optimization problem. All variables are referenced by their `id` in expressions, just like parameters. For example, if a model defines a variable with `id: generation`, it can be used  in an expression as:

```yaml
expression: generation * generation_cost
```

In such use, `generation` represents the variable’s value, and `generation_cost` is a parameter.

Variables can be **continuous**, **integer** or **binary**.

A crucial rule is that all expressions must be linear. This means non-linear combinations of variables are not allowed. Each term in an expression can be at most a variable multiplied by a constant or parameter. The expression cannot include products or divisions where a variable appears in a non-linear way. Violating this will result in an invalid model definition.
Some examples of prohibited expressions (non-linear in variables):

- `variable_a * variable_b` – product of two variables

- `3 / variable_a` – a variable in the denominator (non-linear reciprocal)

- `binary_var * continuous_var` – product of two variables, even if one is binary (still nonlinear)

### Time and Scenario Dependence of Variables

Variables inherently can have a value for each time step (and scenario) unless defined or used in a way that makes them constant. If a variable is time-dependent, it means conceptually there is a vector of that variable across the simulation timeline (e.g. $x_t$ for each hour $t$). Likewise, a scenario-dependent variable has independent values per scenario $s$. The **Mathematical Expression Syntax** does not require writing an index for a time-dependent variable in most cases; instead, the context of the constraint or objective will determine how it’s applied (explained under [**Time Operators**](#time-operators-and-indexing)).

If a variable is time-dependent (or scenario-dependent), it can only be used in a constraint that is also time-dependent (or scenario-dependent), or else aggregated appropriately. In practice, this means if a time-indexed variable is included in an expression, that expression is treated as a separate equation at each time step by default (the interpreter *unfolds* the equation over time). Similarly, scenario-indexed variables lead to constraints unfolding per scenario.

## Ports

Ports are the mechanism by which models exchange mathematical expressions. A port has one or more fields with each field carrying an expression. **Mathematical Expression Syntax**  allows users to reference port fields in expressions using the notation `port_id.field_id`. This is essentially a way to use expressions coming from other connected models.

When using a port field in an expression, the same dependency rules apply: if the expression of a port varies by time or scenario (which is deduced from how it’s defined – typically depending on time-dependent variables or parameters), then it can only be used in time-dependent or scenario-dependent constraints respectively.

If a port’s expressions need to be used in a time-independent manner (for example, when calculating a sum over the full time horizon), an aggregator must be applied to remove the time index. See the section on the [**Time Summation Operator**](#time-summation-full-horizon-sumx) for details. A practical implementation is provided in [`basic_models_library.yml`](https://github.com/AntaresSimulatorTeam/GEMS/blob/main/libraries/basic_models_library.yml) where the `emission_port` is used to support pollutant-related constraints.

### Port Operator

A single port on a model can have multiple connections feeding into it (multiple components can connect to the same port of this component). To aggregate all incoming values of a port field, **Mathematical Expression Syntax**  provides a special operator:

- `sum_connections(port.field)` – this returns the sum of the specified field across all incoming connections to the given port. It effectively adds up the values of that field from every other component connected to the port. The result of `sum_connections` can be used like any other term in an expression. If there are no incoming connections, the sum is simply 0.

Use `sum_connections` in constraints that need the combined effect of multiple inputs. For example, a balance node model might require that the sum of all power flows equals zero (First Kirchhoff Law). Assuming the port is injections and the field is flow, the model’s constraint could be:

```yaml
expression: sum_connections(injections.flow) = 0
```

This constraint will enforce that the total of flow from all connected components on port injections is zero.

### Direct port field usage

Direct usage of a port’s field (e.g. `balance_port.flow`) inside a constraint is not permitted in [GEMS](../index.md). Any attempt to reference a port field directly in a constraint will result in an error. Even when a port has only a single incoming connection, the `sum_connections` operator must be used to include that port’s field in constraint expressions. Direct references to port fields are allowed exclusively in the **extra-output** section of a model. This rule enforces proper modeling practices by making all port contributions explicit and avoids errors in systems with multiple connections.

**Example**: Instead of writing a constraint like `balance_port.flow = 0` (which will cause an error), use the operator to sum the port’s value:

```yaml
# Incorrect usage (will cause an error):
expression: balance_port.flow = 0
 
# Correct usage (using sum_connections):
expression: sum_connections(balance_port.flow) = 0
```

### Weighted connections (Proposed)

!!! warning "Design proposal — not yet implemented"
    This section describes a **proposed** extension. It is implemented neither in GemsPy nor in
    Antares Simulator. It is documented here to gather feedback on the design.

Some data belongs to a **pair of connected components**, not to either of them: the PTDF of a
flow-based constraint with respect to a bidding zone, the coefficient of a link flow in a binding
constraint, the participation factor of a unit in a reserve. Such data is a **connection weight**.
The library declares it, with its dimensions, as a [port weight](input-files/library.md#port-weights)
of the port that receives the field. The system file gives one value per connection, as a
[connection weight](input-files/system.md#connection-weights). A weight `w` of port `p` is read
inside `sum_connections`, multiplied by a field `f` of `p`:

```yaml
expression: sum_connections(terms.coef * terms.flow) <= rhs   # sum over connections k of coef_k * flow_k
```

- `sum_connections(p.w * p.f)` is the sum, over the connections *k* of `p`, of `w_k · f_k`: the
  weight of connection *k* times the field emitted on it. With no connection, it is 0. Its time and
  scenario dependence is the union of those of `w` and `f`.
- The operand is exactly one field of `p`, times zero or more weights of `p` in any order, so it is
  always linear. This is the only grammar change: `sum_connections` accepts `port.id ('*' port.id)*`
  instead of a single `port.field`.
- `sum_connections(p.f)` keeps its meaning, unweighted. The same port can be read weighted in one
  expression and unweighted in another, and one weight can multiply several fields.
- `p.w` is allowed **only inside `sum_connections`**: never bare, not even in an extra-output, and
  never in a port-field definition.

**With custom sets.** If the [custom sets proposal](https://github.com/AntaresSimulatorTeam/GEMS/pull/207)
is adopted, a weight may be `indexed-by` sets of its model, including **local** sets. Local sets
still never cross a port: the weight is declared, valued and evaluated by the same component, and
only the emitter's field crosses. In general, *a quantity may carry a local set of a model only if
it is evaluated only within components of that model.* The custom-sets rules extend as follows:
weights drive the unfolding of a constraint, like set-indexed parameters; `sum_connections(p.w * p.f)`
carries the sets of `w` and `f`, aligned on shared global sets and crossed otherwise; headered tables
also cover [connection-weight tables](input-files/data-series.md#connection-weight-tables-proposed),
whose header can make a port id meet a set id.

**Example: a flow-based domain (excerpt of a model).** The PTDF of each critical network element
(CNEC) with respect to each zone or HVDC link is a weight indexed by the local set `cnec`:

```yaml
- id: fb_domain
  sets: [{id: cnec}]
  parameters:
    - {id: ram, indexed-by: [cnec], time-dependent: true, scenario-dependent: false}
  ports:
    - id: zones                  # connected to the components emitting each zone's net position
      type: flow
      weights:
        - {id: ptdf, indexed-by: [cnec], time-dependent: true, scenario-dependent: false}
    - id: links                  # connected to the out_port of HVDC links
      type: flow
      weights:
        - {id: ptdf, indexed-by: [cnec], time-dependent: true, scenario-dependent: false}
  binding-constraints:
    - id: cnec_limit             # one row per CNEC, time step and scenario
      expression: sum_connections(zones.ptdf * zones.flow) + sum_connections(links.ptdf * links.flow) <= ram
    - id: region_balance         # same port, unweighted
      expression: sum_connections(zones.flow) = 0
```

The library lists no zone, link or CNEC count: zones and links are the domain's connections in the
system file, and the PTDFs are their weights.

#### Open questions on weighted connections

The choices above are provisional. Feedback is welcome on the following points in particular.

1. **Product or view.** The alternative to the product is a *weighted view* declared on the port
   (`{id: ptdf_flow, field: flow}`) and read as `sum_connections(zones.ptdf_flow)`. It needs no
   grammar change, but hides the weighting from the expression and needs an extra `weight` key to
   share one weight between fields (e.g. one participation factor for upward and downward reserve).
   Conversely, should the product allow more, such as a weight times an expression? That would need
   per-term linearity rules.
2. **Default values.** A forgotten weight is an error. Should a weight declare a default (e.g. `0`
   or `1`) instead?
3. **Data layouts and keys.** Should both layouts (on the connection, one table per port) be kept?
   Should the key column be named after the port, or fixed (e.g. `connection`), since a port id can
   collide with a set id or with `time`, `scenario` or `value`? Should keys default to the remote
   component's id, or should every weighted connection carry an explicit `id`? Should the
   component-level key be `port-weights`, as proposed, or `weights`, as on connection entries?
4. **Scenario-dependent weights.** Are they mapped through the `scenario-group` of the component
   that owns the port, or through a group set on the connection? Does a table's `scenario` column
   hold data-series column indices, as in the [scenario builder](input-files/scenario-builder.md)?
5. **Emitter-side weights**, e.g. a national load spread over nodes with distribution keys. Should
   they be in scope? They cross the port and need their own rules; a default of `1` (question 2)
   would partly cover them with receiver-side weights.
6. **One variable or constraint per connection**, e.g. an aggregator owning a variable per connected
   site, which weights cannot express. If the connections of a port later become a set of its model,
   should port weights be defined from the start as parameters indexed by that set?
7. **Sign and orientation.** A weight applies to the field emitted on the port the receiver is wired
   to: wiring a link's `in_port` instead of its `out_port` flips the sign. Is a documented convention
   enough, or are dedicated port types needed?

## Time Operators and Indexing

**Mathematical Expression Syntax**  provides convenient time operators to refer to specific time-indexed values or to aggregate over time. These operators apply to time-dependent parameters, variables, or port fields.  Note that time indices are 0-based (typically, 0 = first time step).

A **time shift**, a time index or a time sum with bounds must apply to an expression that depends on time: with `y` time-independent, `y[t-1]`, `y[0]` or `sum(t-1 .. t, y)` is rejected, while `sum(y)` is accepted.

### **Current time step** `[t]`

This optional suffix denotes the value at the current time index. It is implied by default, meaning if a time-dependent element is used in a time-indexed constraint, there is no need to explicitly write `[t]` – the system assumes the current time step’s value. However, it can be included for clarity.

For example:

```yaml
expression: generation[t] * 0.5
expression: generation * 0.5
```

In the first expression, `generation[t]` explicitly refers to the generation at time `t`, and is equivalent to the second expression, `generation`, when used in a time-dependent context.

### **Explicit index** `[N]`

Using an integer expression *N* in square brackets accesses the value at the *N_th* time step. 

!!! example
    `X[5]` refers to the value of time-dependent element *X* at the *6th* time period. 

The index *N* may combine numbers and time-independent parameters (declared `time-dependent: false`, see [Parameters](input-files/library.md#parameters)) with `+ - * / ^`, parentheses `( )` and the functions `floor`, `ceil`, `round`, `abs`, `max`, `min`, `expec`, and must evaluate to an integer. Variables, port fields, sums and time operators are not allowed inside time index function.

!!! example
    `X[parameter_idx]` or `X[ceil(d / 2)]` are correct. 
    `X[a * (-1)]` is correct, while `X[a * -1]` is wrong.

### **Relative shift** `[t+N] / [t-N]`

This allows shifting the time index forward or backward by *N* steps. For example, `X[t+1]` is the value of *X* at the next time step, and `X[t-1]` is the previous time step. 

The offset *N* follows the same rules as an [explicit index](#explicit-index-n), like `X[t - ceil(d / 2)]`. A shifted index that falls outside the block is rounded by default; see [`out-of-bounds-processing`](input-files/optimization-configuration.md#out-of-bounds-processing).
This is commonly used for cyclic constraints such as storage dynamics.

```yaml
expression: levels[t+1] = levels + injection - withdrawal
```

Here, when `t` corresponds to the last time step, `levels[t+1]` is the same as `levels[0]`.

### **Time summation (full horizon)** `sum(X)`

Denotes the sum of the time-dependent operand *X* over the entire optimization horizon. `sum(X)` produces a single scalar equal to the sum of *X* over every time step from `0` to the [`last-time-step`](input-files/solver-optimization.md#simulation-horizon) (inclusive).

!!! note "Difference `sum` from `sum_connections`"
    - `sum(X)` : aggregate a time-dependent quantity **across time steps** (temporal summation).
    - `sum_connections(port.field)` : aggregates a port field **across connected components** (structural summation). See [Port Operator](#port-operator).

    For the full specification of these operators, see the [Antares Modeler Expressions reference](https://antares-simulator.readthedocs.io/en/latest/reference/modeler/09-expressions/#time-operators).

### **Time summation (range)** `sum(S .. E, X)`

Sums the operand *X* from time *S* to time *E*, both included. The operand must depend on time. *S* and *E* follow the rules below.

1. **A bound is relative or absolute, and the two can be mixed.** A relative bound contains *t* (`t`, `t + k`, `t - k`). An absolute bound is an expression without *t*, read as a time index in the block. `sum(0 .. t, X)` mixes both, for a cumulative sum.
2. **An absolute bound, and the offset `k` of a relative bound `t + k`, follow the rules of an [explicit index](#explicit-index-n).** They evaluate to integers and use only time-independent parameters: `d_min_up` in `sum(t - d_min_up + 1 .. t, nb_starting) <= nb_units_on` needs `time-dependent: false` in the library. When a bound varies per component or per scenario, so do the summed window and the sum.
3. **A start after the end gives an empty sum.** `sum(S .. E, X)` with *S* > *E* is `0`, whatever the kind of bound. An empty sum reads no time step.
4. **Out-of-block time steps follow [`out-of-bounds-processing`](input-files/optimization-configuration.md#out-of-bounds-processing)**, for absolute and relative bounds alike. In a block of 168 time steps, `sum(-1 .. 1, X)` sums time steps 167, 0 and 1 in `cyclic` mode; in `drop` mode, the constraint is skipped at every time step.
5. **The bounds decide whether the sum depends on time** (see [Time-Dependent Constraints vs. Aggregation](#time-dependent-constraints-vs-aggregation)):
    - absolute `..` absolute: no. The window is the same at every *t*, so `sum(0 .. 2, x) <= 100` is a single constraint.
    - relative `..` relative: only if the operand does. The window moves with *t* but keeps its length.
    - mixed: yes. The number of terms changes with *t*.

| Expression | Validity |
|---|---|
| `sum(t - 1 .. t, x)`, `sum(0 .. 2, x)`, `sum(0 .. t, x)` | Yes |
| `sum(t - ceil(d / 2) .. t, x)`, with `d` time-independent | Yes |
| `sum(t - k .. t, x)` or `sum(0 .. k, x)`, with `k` declared time-dependent or omitting the flag | No, even if `k`'s data is constant |
| `sum(t - 1 .. t, y)`, with `y` time-independent | No, the operand must depend on time |
| `sum(0 .. y, x)`, with `y` a variable | No |
| `sum(0 .. d[0], x)` or `sum(0 .. d[t - 1], x)` | No, a bound contains no time operator |

Using these time operators, advanced temporal constraints can be created. For example:

```yaml
# Relative bounds: each period's production <= average of the next 3 periods
expression: production[t] <= (1/3) * sum(t .. t+3, production)

# Absolute bounds: total production over the first 24 time steps of the block
expression: sum(0 .. 23, production) <= daily_quota

# Mixed bounds: cumulative production since the start of the block
expression: sum(0 .. t, production) <= cumulative_cap
```

## Constraints

A constraint is described by a single expression containing a comparison operator (`=`, `<=`, or `>=`). The left and right sides must be a linear expressions. Here are the key points about constraints:

- A constraint must have exactly one comparison operator dividing the expression. For example: `generation <= capacity` or `supply = demand`.
- The expression on each side of operators `=/<=/>=` can include any allowed terms: constants, parameters, variables, port fields (subject to the linearity and dependency rules).

**Example:** In the generator model example below, an internal constraint ensures the generator’s minimum output when it’s on:

```yaml
expression: active_power >= is_on * min_active_power
```

### Time-Dependent Constraints vs. Aggregation

If a constraint expression includes any time-indexed element (e.g. a time-dependent variable), that constraint implicitly applies at each time step across the horizon. In other words, the model interpreter *unfolds* it into a series of constraints, one per period `t`. To instead enforce a single aggregate constraint across time, `sum(...)` aggregator should be used in constraint expression.

|  Constraint | Functionality  |
| -----------  | ----------  |
|`x[t] <= 100`| For each time-step apply constraint|
|`sum(x) <= 100`| Single constraint over entire time horizon|
|`sum(0 .. 2, x) <= 100`| Single constraint: absolute bounds give the same window at every *t*|
|`sum(t - 2 .. t, x) <= 100`| For each time-step apply constraint: the window moves with *t*|
|`sum(0 .. t, x) <= 100`| For each time-step apply constraint: with mixed bounds, the number of terms changes with *t*|

## Objective Function

Objective function is described by an expression which should be a linear expression of variables, parameters, and scalars.

**Example:** A generator might have an objective term for its production cost:

```yaml
expression: sum(generation * generation_cost)
```

## Additional Operators

### Scenario Operator

[GEMS](../index.md) can handle multiple scenarios  for data and variables. These scenarios are independent or coupled for two-stage stochastic optimization. Scenario-dependent parameters or variables have values that differ by scenario (similar to having an extra scenario index s). **Mathematical Expression Syntax**  currently provides an operator to aggregate across the scenario dimension:

- **expec(X)** aggregator: where `X` is the scenario-dependent operand, this operator computes its expected value (i.e. its scenario-wise average).

### Dual Operators

In some cases, there is a  need to access dual results of variables or constraints of the linear problem. Depending on the case, the dual unary operator is :

- dual result of a variable whose id is `my_var` is accessed by `-reduced_cost(variable_id)`
- dual result of a constraint whose id is `my_constraint` is accessed by `dual(constraint_id)`

### Variable Bound Operators

!!! note "Only available in GemsPy"
    `lower_bound` and `upper_bound` are only available in GemsPy (from v0.2.0). Antares modeler
    does not support them: it rejects expressions that use them.

The bounds of a variable, as used by the solver, are accessed by two unary operators:

- lower bound of a variable whose id is `my_var` is accessed by `lower_bound(my_var)`
- upper bound of a variable whose id is `my_var` is accessed by `upper_bound(my_var)`

The operand must be the id of a variable of the model. The result has the same time and scenario dependence as that variable.

These operators give the bounds of the last solve. They are usually the bounds declared in the [library](input-files/library.md#variables), except for components whose [integer strategy](input-files/system.md#integer-strategy) is `heuristic`: the heuristic changes some bounds before the second solve, and these operators then give the changed bounds.

Like the dual operators, they read results of the solve, so they can only be used in the context of extracting results: in [extra outputs](input-files/library.md#extra-output), or in [port field definitions](input-files/library.md#port-field-definition) used by them.

```yaml
extra-outputs:
  - id: min_units_on
    expression: lower_bound(nb_units_on)
```

### Power Operator

This binary operator `^` is used within any expression, but with following restrictions.

In the context of a linear problem construction, its operands can only be literals or parameters.

```yaml
expression: parameter_1^(1 + parameter_2)
```

 In the context of extracting results, its operands can be literals, parameters or variables.

```yaml
expression: variable_1^(1 + parameter_1)
```

### Min/Max Operators

These n-ary operators `max(u, v, ...)`/`min(u, v, ...)` are used within any expression, but with following restrictions.

 In the context of a linear problem construction, its operands can only be literals or parameters.

```yaml
expression: parameter_1 < max(parameter_2, 100)
```

 In the context of extracting results, its operands can be literals, parameters or variables.

```yaml
expression: min(variable_1, parameter_1)
```

### Floor/Ceil/Abs/Round Operators

These unary operators `floor(X)`, `ceil(X)`, `abs(X)`, and `round(X)` (round-half-to-even) are used within any expression, but with the following restrictions:

  When `X` is time-dependent (a parameter, variable, or port field with time dimension), the operators apply pointwise on the underlying time-series.

  In the context of a linear problem construction (any context but **extra-output**), the argument of `floor`, `ceil`, `abs`, or `round` must not depend on decision variables.

```yaml
expression: floor(parameter_1 * 2)

expression: ceil(parameter_1 / 2)

expression: abs(parameter_1 - parameter_2)

expression: round(parameter_1 / 3)
```

In the context of **extra-output**, the argument can include decision variables since they are evaluated after solving.

```yaml
expression: abs(variable_1 - parameter_1)

expression: round(variable_1 / parameter_1)
```

`round(X)` uses round-half-to-even (banker's rounding), consistent with Python 3 and NumPy behaviour.

