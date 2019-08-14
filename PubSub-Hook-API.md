## usePubSub

The **`usePubSub`** hook subscribes a React _function_ component to a **topic**.

The hook takes two arguments:

1. Topic (`topic`)
2. Default State (`defaultState`)

The hook returns a `SubscriptionTuple` type, which is an array containing three elements as follows:

|Tuple Element Index|Tuple Element Description|
|-----|-------|
|0|The **_topic's current state value_**. This is similar to the first element returned from the `useState` React hook, except that the state is shared by all subscribers of the topic.|
|1|The _**topic's publish method**_. Likewise, this is similar to the second element returned from the `useState` React hook, except that the value dispatched will notify all subscribers of this topic of the new state value (i.e. the dispatch is not just localized to the calling component).|
|2|The _**topic's un-subscribe method**_, which when called will remove the calling component from the topic's subscription list and will also no longer allow the component to publish state to the topic.|

### ES6 Import

```javascript
import { usePubSub, PubSubTupleIndex } from 'treble-hook'
```

### Typescript syntax:

When using Typescript, the **usePubSub** hook accepts a generic identifier that determines the data type for the topic's state value. This data type will be enforced by the Typescript compiler at build time so that all default state and published state adhere to the declared type.

```typescript
const [month, pubMonth, unpubMonth] = usePubSub<string>('ActiveMonth', 'May')

useEffect(() => {

  console.log('By default, the month is:', month)
  // will log "By default, the month is: May"

  pubMonth('July')

}, [])

useEffect(() => {

  console.log('The month is now:', month)
  // will log "The month is now: July"

}, [month])

```

If only the state value is desired, the other tuple elements can be ignored:

```typescript
const [month] = usePubSub<string>('ActiveMonth', 'May')
```

If only the publish method is desired, then to avoid unused variable linting errors, the `PubSubTupleIndex` enum can be utilized:

```typescript
const pubMonth = usePubSub<string>('ActiveMonth', 'May')[PubSubTupleIndex.Publish]

pubMonth('July')
```

### Non-Typescript syntax:

```javascript
const [month, pubMonth, unpubMonth] = usePubSub('ActiveMonth', 'May')
```

If only the publish method is desired, then the respective tuple element index can be used:

```javascript
const pubMonth = usePubSub('ActiveMonth', 'May')[1]

pubMonth('July')
```






