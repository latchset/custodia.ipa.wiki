# Requirements for FreeIPA

## ```ipalib``` should behave like a library

* don't assume that service has a ```$HOME``` directory or writeable ```$HOME```. Instead the library should take separate paths for log and cache directories.
* don't grow log file without limits, use something like https://docs.python.org/3/library/logging.handlers.html#timedrotatingfilehandler to rotate files

## ```ipalib``` should be concurrency safe / document concurrency isues

* multi-process safe (soft requirement for Custodia)
* fork safe for forking server architecture (hard requirement for Custodia)
* multi-threading safe (not required for Custodia)
* async safe

### requirements

* don't write to a single file, don't use file locking. Use tempfile with sync and atomic rename.
* provide API to properly re-initialize API and libs after fork

## vault operations should be fast and scale up

As fast as possible, and even faster

## Stable API

* ```ipalib.api```
  * ```bootstrap()```
  * ```isdone()```
  * ```finalize()```
* ```ipalib.api.Backend```
  * ```rpcclient.connect()```
  * ```rpcclient.disconnect()```
  * ```rpcclient.isconnected()```
* ```ipalib.api.Command```
  * all ```vault*``` commands

## Reduce dependencies

Custodia IPA will be deployed in containers. Less dependencies means smaller containers and less security updates. The requirement was raised by potential users / customers.