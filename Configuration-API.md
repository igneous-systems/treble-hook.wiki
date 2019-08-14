The treble-hook configuration API exposes options that control certain run-time behaviors. As of the GA release, there are only two different configuration settings; however, the structure is there to add more configuration options in the future.

There are two scopes of configuration available in treble-hook:

* Module configuration
* Topic configuration

## Module Configuration

This is just what it sounds like...settings that apply across all of treble-hook in an application. Currently, the following module-level settings are available:

### suppressDupeStateWarning

The **`suppressDupeStateWarning`** setting is a boolean that will turn on/off the warning messages that are logged to the browser console when duplicative state is attempted to be published for a topic. The default value for this setting is `false`.

It's noteworthy to mention that if you employ the `process.env.NODE_ENV` setting in your app (which is provided by Create React App), the warnings will only log if `process.env.NODE_ENV === 'development'`, regardless of the `suppressDupeStateWarning` setting; otherwise, warnings will be logged all the time if the suppress setting is not set.


## Topic Configuration

Likewise, this is what it sounds like...it allows you to apply different settings to different topics.
