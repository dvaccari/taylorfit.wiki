# Engine API

The engine starts up with a single model that it maintains, with defaults in place. Thus, there is no need to provide an initial set of arguments to instantiate the model (as was the case in previous versions).

Communication with the engine can be viewed as a socket-like connection with two-way messaging. This documentation will be split up into messages that the engine accepts and those that it emits.

- app &#x21E8; engine
  - [setData](#setdata)
  - [setExponents](#setexponents)
  - [setMultiplicands](#setmultiplicands)
  - [setDependent](#setdependent)
  - [setLags](#setlags)
  - [subset](#subset)
  - [addTerm](#addterm)
  - [removeTerm](#removeterm)
  - [clear](#clear)
  - [getStatisticsMetadata](#getstatisticsmetadata)
  - [unsubscribeToChanges](#unsubscribetochanges)
  - [subscribeToChanges](#subscribetochanges)
- engine &#x21E8; app
  - [candidates](#candidates)
  - [model:{label}](#modellabel)
  - [progress.start](#progressstart)
  - [progress](#progress)
  - [progress.end](#progressend)
  - [statisticsMetadata](#statisticsmetadata)
  - [error](#error)


## app &#x21E8; engine
Messages understood and received by the engine. If the engine receives a message that does not match any of the following, it will emit an [error](#error).

### setData
Assigns a dataset to the model for the given `label`. This will clear all cached information and terms in the model for the given `label`.

```js
{
  type: 'setData',
  data: {
    data: [[number], [number], ...] // MxN matrix
    label: string
  }
}
```
Response: [candidates](#candidates), [model:{label}](#modellabel)

### setExponents
Sets the list of exponents to consider for candidate terms. A candidate term can potentially contain a column raised to any power specified in this list. An exponent can be any real number.

```js
{
  type: 'setExponents',
  data: [number, number, ...] // list of exponents
}
```
Response: [candidates](#candidates), [model:{label}](#modellabel)

### setMultiplicands
Sets the maximum number of multiplicands that can appear in any candidate term. A candidate term cannot be composed of more than `n` columns multiplied together
```js
{
  type: 'setMultiplicands',
  data: number // n - the maximum number of multiplicands
}
```
Response: [candidates](#candidates), [model:{label}](#modellabel)

### setDependent
Sets the column in the dataset which is to be considered the dependent variable (or the variable which is to be predicted, a.k.a. **y**). Must be a valid index within the provided data set.

```js
{
  type: 'setData',
  data: +integer // index of dependent column
}
```
Response: [candidates](#candidates), [model:{label}](#modellabel)

### setLags
Sets the potential lag values to consider when computing candidate terms. A lag value is an integer that a column is to be shifted down by (for instance, lag = 2 will shift a column down 2 rows). This is useful for time-dependent data in which previous recordings may be helpful in predicting latter values. A lag value can only be positive (otherwise this would mean using future data to predict the present).

```js
{
  type: 'setLags',
  data: [+integer, +integer, ...] // list of lag values
}
```
Response: [candidates](#candidates), [model:{label}](#modellabel)

### subset
Assigns a set of rows to be used / specifies a range (start, end) to be considered for the dataset specified by `label`.

```js
{
  type: 'subset'
  data: {
    start: +integer // index of row to start at
    end: +integer   // index of row to end at
  }
}
OR
{
  type: 'subset'
  data: {
    rows: [+integer, +integer, ...] // arbitrary row indices to use
  }
}
```
Response: [candidates](#candidates), [model:{label}](#modellabel)

### addTerm
Adds a term to the model. A term is defined by a set of (column, exponent, lag) triples.

For instance, `[[1,1,0], [2,3,0], [3,1,1]]` = **X<sub>1</sub> * X<sub>2</sub><sup>3</sup> * X<sub>3,lag 1</sub>**

A term does not necessarily need to be a candidate term in order to be added.

```js
{
  type: 'addTerm',
  data: [ [col,exp,lag], [col,exp,lag], ... ] // set of column, exponent, lag triples that define a term
}
```
Response: [candidates](#candidates), [model:{label}](#modellabel)

### removeTerm
Removes a term from the model. Terms are specified in the same way as they are for [addTerm](#addTerm).

```js
{
  type: 'addTerm',
  data: [ [col,exp,lag], [col,exp,lag], ... ] // set of column, exponent, lag triples that define a term
}
```
Response: [candidates](#candidates), [model:{label}](#modellabel)

### clear
Removes all terms from the model and wipes the cache clean, like a self-cleaning oven! Magic!

```js
{
  type: 'clear'
}
```
Response: [candidates](#candidates), [model:{label}](#modellabel)

### getStatisticsMetadata
Gets the metadata for each statistic, including sort order and other information.

```js
{
  type: 'getStatisticsMetadata'
}
```
Response: [statisticsMetadata](#statisticsmetadata)

### unsubscribeToChanges
Turns off notifications about the model and candidates whenever a parameter changes (ordinarily model & candidates are automatically sent, this prevents that...it is ideal for loading when a lot of these settings are adjusted in a short amount of time).

```js
{
  type: 'unsubscribeToChanges'
}
```

### subscribeToChanges
Turns on notifications about the model and candidates whenever a parameter changes. By default, this is on. However, if [unsubscribeToChanges](#unsubscribetochanges) was called at any point, this turn updates back on.

```js
{
  type: 'subscribeToChanges'
}
```
Response: [candidates](#candidates), [model:{label}](#modellabel)


## engine &#x21e8; app
Messages emitted by the engine. Be sure to have handlers for each event if applicable in order to stay up-to-date with the engine.

### candidates
Contains a list of candidate terms along with statistics for each candidate which show reflect the model *if the term were to be included into the model*.

```js
{
  type: 'candidates'
  data: [ {
    coeff: number,
    term: [ [col,exp,lag], ... ],
    stats: {
      AIC: number,
      BIC: number,
      Rsq: number,
      t: number,
      F: number,
        ...
    }
  }, ... ] // for each candidate
}
```

### model:{label}
Contains statistics for the model as well as for each term within the model. `label` is replaced with the dataset label (`fit`/`test`/`validation`).

```js
{
  type: 'model:{label}' // e.g. 'model:fit' | 'model:test' | 'model:validation'
  data: {
    stats: {
      AIC: number,
      BIC: number,
      Rsq: number,
        ...
    },

    terms: [ {
      coeff: number,
      term: [ [col,exp,lag], ... ],
      stats: {
        AIC: number,
        BIC: number,
        Rsq: number,
        t: number,
        F: number,
          ...
      }
    }, ... ], // for each term in the model

    predicted: [ number ], // predicted values for the response variable
    residuals: [ number ], // residual errors
    graphdata: [ [x, y], [x, y], ... ] // list of coordinates to plot
  }
}
```

### progress.start
Indicates that some long-running process is just beginning. It might be a good idea to bring up a progress bar for the user.

```js
{
  type: 'progress.start'
}
```

### progress
Indicates an update on some long-running process and provides values that reflect how far along the process is towards completion.

```js
{
  type: 'progress'
  data: {
    curr: number   // curr <= total
    total: number
  }
}
```

### progress.end
Indicates that the long-running process stated by [progress.start](#progressstart) has just finished.

```js
{
  type: 'progress.end'
}
```

### statisticsMetadata
Contains metadata about each statistic passed through with a term or with the model, including sort order and other relevant information. Note that some statistics may not have some of these fields defined, in which case the defaults should be used.

#### `id`
Identifier of the statistic. This is the property that will appear in `stats` objects attached to candidate terms or the model.

#### `sort`
- `>` - ascending order (1 before 2)
- `<` - descending order (2 before 1)
- `|>|` - ascending order of absolute values (1 before -2, 2 before -3)
- `|<|` - descending order of absolute values (-2 before 1, -3 before 2)

#### `globalOnly`
Whether or not the statistic should be displayed only on the global statistics table. If `true`, the statistic is considered unimportant for evaluating candidate terms.

#### `candidateOnly`
Whether or not this statistic is to be displayed next to candidates only and ignored for the model.

#### `displayName`
Name to use for display purposes.

#### `default`
If this is true, it should be selected by default when displaying candidates. Sort by whichever.

```js
{
  type: 'statisticsMetadata'
  data: [
    {
      id: string                       // e.g. "Rsq", "t", "pt", ...
      sort: '>' | '<' | '|>|' | '|<|'  // (default: '>')
      globalOnly: boolean              // (default: false)
      candidateOnly: boolean           // (default: false)
      format: 'int' | 'float'          // (default: 'float')
      default: boolean                 // (default: false)
    },
    ...
  ]
}
```

### error
This is emitted whenever the engine receives an invalid message. The `data` field will contain a message describing the error.

```js
{
  type: 'error',
  data: string   // error message
}
```