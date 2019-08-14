## tldr;

```typescript
import { configPubSub } from 'treble-hook'

//
// you'll want to do this somewhere higher
// up in your application (e.g. in App.ts/App.js)
//
configPubSub({
  suppressDupeStateWarning: true,
  topicConfig: {
    'My Most Awesome Topic': {
      allowDupeState: true,
    },
    'My Second-Most Awesome Topic': {
      allowDupeState: false,
    },
  },
})
```

## Overview

The treble-hook configuration API exposes options that control certain run-time behaviors. As of the GA release, there are only two different configuration settings; however, the structure is there to add more configuration options in the future.

There are two scopes of configuration available in treble-hook:

* Module configuration
* Topic configuration

## Module Configuration

This is just what it sounds like...settings that apply across all of treble-hook in an application. Currently, the following module-level settings are available:

### suppressDupeStateWarning

The **`suppressDupeStateWarning`** setting is a boolean that will turn on/off the warning messages that are logged to the browser console when duplicative state is attempted to be published for a topic. The default value for this setting is `false`.

It's noteworthy to mention that if you employ the `process.env.NODE_ENV` setting in your app (which is provided by Create React App), the warnings will only log if `process.env.NODE_ENV === 'development'`, regardless of the `suppressDupeStateWarning` setting; otherwise, warnings will be logged all the time if the suppress setting is not set.

### topicConfig

The **`topicConfig`** setting is a _logical_ map (i.e. object literal) of topic-level settings that will be applied for a respective topic. See the Topic Configuration section for settings that are currently supported for each topic.

## Topic Configuration

The topic configuration allows different settings to be applied on a topic-by-topic basis. Currently, the following topic-level settings are available:

### allowDupeState

The **`allowDupeState`** setting is a boolean that controls whether or not you want treble-hook to actually publish (aka dispatch) state issued from a publish call when the topic's current state value is _logically_ the same as the value being published. By default, **allowDupeState** is `false` as treble-hook leans towards the scenario of saving unnecessary re-renders from duplicative state being dispatched. However, there are certainly times when it may be desired to have duplicative state cause a re-render, thus the need for this setting to be at the topic-level.
 
It was just mentioned that treble-hook determines if state is _logically_ the same. To clarify, when current state and new published state are compared, a simple `JSON.stringify()` is issued for both states and then compared. This is by no means a true test of content equality, rather a simple way to check for duplicative state that we believe has good coverage, considering how state is likely being managed in an application. We are serious about not bringing in any dependent packages, thus the reason for using the standard JSON approach.

The obvious downside to this approach is that if your state structures/properties are not consistently ordered the same way, then this equality check will always return `false`. But we believe that's fine (for now). In the future, we may expose a middleware approach to allow a comparison function to be configured so that the consuming application can decide how to compare, while still ensuring no 3rd party dependencies within treble-hook.

An [enhancement issue already exists](https://github.com/igneous-systems/treble-hook/issues/11) to track the future addition of this configuration feature. If you feel this is something you think is valuable, please vote for the enhancement and it will help with its prioritization.