# This page contains older changes for version 4.x no longer listed in Readme:

##### Changes in 4.3.1 (2023-10-03):
   - Provide classloader to ServiceLoader in TransportBuilder (for loading actual transports) and AbstractTransport (for loading IMessageReader/Writer implementations), thanks to [cthbleachbit](https://github.com/cthbleachbit) ([#210](https://github.com/hypfvieh/dbus-java/issues/210), [PR#211](https://github.com/hypfvieh/dbus-java/issues/211))
   - Added missing `connect()` method to `AbstractTransport` to allow connecting the underlying transport manually, thanks to [brett-smith](https://github.com/brett-smith) ([#212](https://github.com/hypfvieh/dbus-java/issues/212))
   - Fixed issue with SASL DATA command when no actual data is sent, thanks to [Prototik](https://github.com/Prototik) ([#214](https://github.com/hypfvieh/dbus-java/issues/214))
   - Fixed SASL AUTH did not read enough data when COOKIE was used, thanks to [Prototik](https://github.com/Prototik) ([#215](https://github.com/hypfvieh/dbus-java/issues/215))
   - Fixed several other issues when using SASL anonymous authentication, thanks to [Prototik](https://github.com/Prototik) ([PR#216](https://github.com/hypfvieh/dbus-java/pull/216))
   - Updated documentation ([#218](https://github.com/hypfvieh/dbus-java/issues/218))
   - Fixed possible issue with used serial numbers in messages because signals may manually incremented the serial without updating global serial ([#220](https://github.com/hypfvieh/dbus-java/issues/220))
   - Updated module-info exports, thanks to [brett-smith](https://github.com/brett-smith) ([#221](https://github.com/hypfvieh/dbus-java/issues/221))
   - Ensure that DBusDaemonThread is terminated when close() is called, thanks to [brett-smith](https://github.com/brett-smith) ([#222](https://github.com/hypfvieh/dbus-java/issues/222))
   - Fixed configured authentication mechanism was always ignored when connecting, thanks to [brett-smith](https://github.com/brett-smith) ([#223](https://github.com/hypfvieh/dbus-java/issues/223))
   - Improved logging and handling of disconnected transports in `DBusDaemon`, thanks to [brett-smith](https://github.com/brett-smith) ([#225](https://github.com/hypfvieh/dbus-java/issues/225))
   - Added additional transport (dbus-java-junixsocket), thanks to [Prototik](https://github.com/Prototik) ([#227](https://github.com/hypfvieh/dbus-java/issues/227)) for providing the implementation
   - Smaller refactorings to avoid code duplication for new transport
   - Use daemon threads in `ExecutorService` for DBus-Sender-Threads ([#234](https://github.com/hypfvieh/dbus-java/issues/234))

##### Changes in 4.3.0 (2023-03-10):

   - Fixed thread priority settings were never passed to thread factory, thanks to [DaveJarvis](https://github.com/DaveJarvis) ([#190](https://github.com/hypfvieh/dbus-java/issues/190))
   - Fixed possible NullPointer dereference in ReceivingService, thanks to [DaveJarvis](https://github.com/DaveJarvis) ([#191](https://github.com/hypfvieh/dbus-java/issues/191))
   - Make ReceivingServiceConfig final in builder, thanks to [DaveJarvis](https://github.com/DaveJarvis) ([#192](https://github.com/hypfvieh/dbus-java/issues/192))
   - Fixed issues with code generator, creating tuple classes without proper imports and having issues creating nested structs (struct in struct) ([#195](https://github.com/hypfvieh/dbus-java/issues/195))
   - Updated dependencies
   - Applied checkstyle suggestions
   - Fixed 'type' was not passed when creating dynamic proxy, thanks to [drivera73](https://github.com/drivera73) ([PR#198](https://github.com/hypfvieh/dbus-java/pull/198))
   - Fixed some possible NullPointerExceptions ([#201](https://github.com/hypfvieh/dbus-java/issues/201), [#202](https://github.com/hypfvieh/dbus-java/issues/202), [#204](https://github.com/hypfvieh/dbus-java/issues/204))
   - Improved encapsulation in BusAddress (and subclasses), deprecated `getParameter(String)` method ([#202](https://github.com/hypfvieh/dbus-java/issues/202))
   - Fixed potentially leaking streams in `SASL` `addCookie()`/`findCookie()` methods ([#205](https://github.com/hypfvieh/dbus-java/issues/205))
   - Replaced old school `PrintStream` file writing with `Files.write` ([#205](https://github.com/hypfvieh/dbus-java/issues/205))
   - Replaced usages of calls to `System.currentMillis()` for locking and waiting due to possible issues when NTP changes time during lock/wait ([#206](https://github.com/hypfvieh/dbus-java/issues/206))
   - Reduced duplicated code ([#206](https://github.com/hypfvieh/dbus-java/issues/206))
   - Updated PMD rules / enabled build failing when PMD/Checkstyle rules are violated
   - Replaced most usages of `System.out.print` and friends in unit tests (use a proper logger instead)
   - Improved logging (changed usage of LoggingHelper, added a better deepToString)
   - Support DBUS_TEST_HOME_DIR system property
   - Fixed issue with broken MethodReturn messages when running as server ([#207](https://github.com/hypfvieh/dbus-java/issues/207))
   - Changed SASL to read responses bytewise to prevent reading to much (and break the following message)
   - Added option to change authentication mode used in DBusDaemon (--auth-mode/-m)
   - Improved handling of broken connections in DBusDaemon
   - Fixed leaking threads in DBusDaemon
   - Fixed `EmbeddedDBusDaemon.startInBackgroundAndWait(long)` did not properly wait for the sender thread to be started ([#208](https://github.com/hypfvieh/dbus-java/issues/208))
   - Fixed DBusDaemon never used `MessageWriter`/`MessageReader` provided on classpath (always used the default implementation)
   - Some refactorings in DBusDaemon/EmbeddedDBusDaemon
   - Improved `AbstractTransport` to support listener connections properly (you have to use `listen()` method now, this allows proper usage of detected `MessageReader`/`MessageWriter` implementation)
   - New option in TransportBuilder to enforce Dbus-Keyring directory permissions (like adviced in DBus Spec). The default is not to check permissions, so the behavior is the same as before (dbus-java didn't care about permissions before)
   - Fixed OSGi packaging

##### Changes in 4.2.1 (2022-09-08):
   - Updated dependencies 
   - Compare bus type names using US locale ([#185](https://github.com/hypfvieh/dbus-java/issues/185))
   - Smaller cleanup/redesign in DBusDaemon
   - Fixed regression: Signals could not be created when using `@DBusInterfaceName("XX")` on signal interface classes ([#186](https://github.com/hypfvieh/dbus-java/issues/186))

##### Changes in 4.2.0 (2022-09-05):
   - Deprecated `TransportBuilder.isListening(boolean)` as method name signals that a `boolean` is returned but `TransportBuilder` is returned. Please use `TransportBuilder.listening(boolean)` instead. Old method will be removed in 4.3.0
   - Applied more PMD/CPD suggestions
   - Deprecated `DBusConnectionBuilder.getSystemEndianness()` and `DirectConnectionBuilder.getSystemEndianness()`, use `BaseConnectionBuilder.getSystemEndianness()` instead
   - Refactoring of `DBusConnectionBuilder` and `DirectConnectionBuilder` to use same base class `BaseConnectionBuilder` to reduce duplicated code
   - Moved receiving thread configuration stuff from `BaseConnectionBuilder` to `ReceivingServiceConfigBuilder`
     to configure receiving thread-pools e.g. use `DBusConnectionBuilder.forSessionBus().receivingThreadConfig().withXXX` and continue either with `.buildConnection()` 
     to get the connection object or `.connectionConfig()` to get back to the chosen connection builder
   - Added methods `withXXXThreadPriority` methods to `ReceivingServiceConfigBuilder` to allow changing the thread priority set for `ReceivingService` thread pool threads  ([#173](https://github.com/hypfvieh/dbus-java/issues/173))
   - Improved handling with different transports and address (e.g. fail early if no transport is provided for given address)
   - Added possibility to add custom retry-handler to `ReceivingService` using the builder
   - `ReceivingService` will now throw `IllegalThreadPoolStateException` (subclass of `IllegalStateException`) instead of `IllegalStateException` directly
   - Use `BusAddress` internally instead of Strings
   - Use subclasses of `BusAddress` in Tcp/UnixTransport
   - Added method `isBusType(String)` to `BusAddress` class which allows checking which kind of transport is used case-insensitive and null-safe
   - Support a custom callback on transports right before connecting (preConnectCallback) ([#174](https://github.com/hypfvieh/dbus-java/issues/174))
   - Reorganized `TransportBuilder`, this will also deprecate a lot of methods (`withXXX`) which were moved to `configure()` (which returns a `TransportConfigBuilder`)
   - Transport configuration is now accessible using the `DBusConnectionBuilder` or `DirectConnectionBuilder` (by using e.g. `DBusConnectionBuilder.forSession().transportConfig()`)
   - New `TransportConfig` supports additional configuration by providing a `Map<String,Object>` which allows passing arbitrary values to the transport
   - Updated SPI `ITransportProvider` which now takes a `TransportConfig` object instead of the timeout int. For compatibility the old method is still present (and will be delegated), but should be considered deprecated and will be removed in the future
   - Improved handling of remaining messages to send when disconnection is happening due to `IOException`. 
   In case the disconnect is forced by an exception the remaining messages will be omitted. Otherwise connection may block because of waiting for a replies for `MethodCall`s.
   It is assumed that a disconnection caused by an exception might have closed the transport already so no further messages may be send or received.
   - Allow setting the SASL user ID manually, thanks to [brett-smith](https://github.com/brett-smith) ([PR#178](https://github.com/hypfvieh/dbus-java/issues/178))
   - Moved all SASL related configuration to SaslConfig bean, deprecated methods in AbstractTransport directly related to that change
   - Removed usage of `AbstractConnection.TCP_ADDRESS_PROPERTY` as this was a special behavior for using/testing `DBusDaemon`
   - `EmbeddedDBusDaemon` will no longer set `AbstractConnection.TCP_ADDRESS_PROPERTY`, instead you have to handle the address you used for construction of `EmbeddedDBusDaemon` yourself
   - `DBusConnectionBuilder.forSessionBus()` will use the same validation applied to system addresses
   - Replaced calls to expensive method calls when logging with call which only gets executed if log level is enabled
   - Changed signal handling to use a matching method instead of relying on having a suitable map-key for every possible signal (causes high memory usage / lots of temporary objects, see [#182](https://github.com/hypfvieh/dbus-java/issues/182))
   - Removed usage of `SignalTuple` class
   - Improved `InputMessageStreamReader` to use a final socket channel and some more final member variables for constant size buffers ([#183](https://github.com/hypfvieh/dbus-java/issues/183))
   - Improved `Message` class to not create superflous `Variant` objects to populate message header ([#184](https://github.com/hypfvieh/dbus-java/issues/184))
   
##### Changes in 4.1.0 (2022-05-23):
   - Fixed regression not allowing to use classes directly implementing `DBusInterface` to be exported on the bus ([#157](https://github.com/hypfvieh/dbus-java/issues/157))
   - Throw AuthenticationException when SASL command was unreadable during logon handshake, thanks to [brett-smith](https://github.com/brett-smith) ([PR#158](https://github.com/hypfvieh/dbus-java/issues/158))
   - Fixed issue with handling signals in wrong order ([#159](https://github.com/hypfvieh/dbus-java/issues/159))
   - Applied changes found by PMD/IntelliJ static code analyzers
   - Deprecated `DBusConnection.newConnection`/`DBusConnection.getConnection`, please use DBusConnectionBuilder
   - Deprecated public constructors of `DirectConnection`, please use DirectConnectionBuilder
   - Added dbus-java-example module which contains samples and demonstration code on how to use dbus-java
   - Fixed issue when exporting nested objects ([#163](https://github.com/hypfvieh/dbus-java/issues/163))
   - Added bom ("Bill of Material") project module, thanks to [mk868](https://github.com/mk868) ([PR#167](https://github.com/hypfvieh/dbus-java/issues/167))
   - Fixed missing value in deprecated annotation; Removed duplicated code, thanks to [mk868](https://github.com/mk868) ([PR#168](https://github.com/hypfvieh/dbus-java/issues/168))
   
##### Changes in 4.0.0 (2021-12-30):
   - Requires at least **Java 11**
   - Added transport which uses native unix sockets provided by Java 16+ (see: [#145](https://github.com/hypfvieh/dbus-java/issues/145))
   - Splitted dbus-java to multiple modules:
      - dbus-java-core: Core dbus-java functions (always required)
      - dbus-java-transport-jnr-unixsocket: Unix socket support based on jnr-unixsocket
      - dbus-java-transport-native-unixsocket: Unix socket support based on native unix sockets (Java 16+ required)
      - dbus-java-transport-tcp: TCP based DBus messaging
      - dbus-java-utils: utilities which may help during development
   - Updated dependencies
