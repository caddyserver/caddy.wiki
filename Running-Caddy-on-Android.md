# This page is obsolete.

So far, there are two confirmed ways to run Caddy on Android: Termux and adb. (If you find another way, please add your instructions!) If you set up your router to forward ports, you should be able to serve live sites with Caddy straight from your phone or tablet. Pretty cool!

# Using [Termux](https://termux.com/) (root not required)

## Method 1: getcaddy.com

This is the easiest way. Ensure curl is installed (`apt install curl`), then:

```bash
curl https://getcaddy.com | bash
```

You can use `-s` to get Caddy with plugins:

```bash
curl https://getcaddy.com | bash -s http.ipfilter,http.jwt
```

Allow the download a minute to start after submitting the command.

Then run `caddy` to start the server!


## Method 2: Build from source

This method downloads and builds Caddy from source directly on your device.

Put these commands into a bash script and run it. You can, of course, customize this as desired. For example, you may replace nano with any other editor in the [list of available packages](https://github.com/termux/termux-packages/tree/master/packages).

```bash
apt install git gcc golang nano
export GOPATH=~/dev
export CGO_ENABLED=0
export PATH=$PATH:$GOPATH/bin
go get github.com/mholt/caddy
```

Note that the build step may take two or three minutes, depending on your device. On the Nexus 9 it takes about one minute.

With your `GOPATH` set and with `$GOPATH/bin` in your `PATH`, you're ready to run Caddy:

```
$ caddy
```

If you want to build Caddy with cgo, use `-buildmode=archive`.




# Side-loading using adb (root not required)

## Method 1: Compile for Linux ARM

Caddy is available for Linux ARM, which means it can run on most newer Android devices.

### Requirements

- Android with ARM architecture
- adb (part of the Android SDK; if you have Android Studio, you already have adb)
- A copy of [Caddy for ARM Linux](https://caddyserver.com/download)

### Basic Instructions

Assuming the ARM binary is called `caddy`, run:

```bash
$ adb push caddy /data/local/tmp
$ adb shell "cd /data/local/tmp; chmod 755 caddy; ./caddy"
```

You may also want to push a Caddyfile to customize how Caddy runs.


## Method 2: Compile using `gomobile`

_Note: This method is incomplete, doesn't do anything useful yet. Just some notes from my tinkering._

### Requirements

- [gomobile](https://godoc.org/golang.org/x/mobile) installed (then run `gomobile init`)
- For some reason, at time of writing, you'll also need XCode installed if you're on a Mac (even if you're only compiling for Android)
- In main.go, `import "golang.org/x/mobile/app"` then modify the `main()` function to be:

```go
func main() {
	app.Main(func(a app.App) {
		run()
	})
}
```
- Make a file called `AndroidManifest.xml` in the `caddy/caddy` folder (where package `main` is) and add this permission: `<uses-permission android:name="android.permission.INTERNET" />`, so for example:

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest
	xmlns:android="http://schemas.android.com/apk/res/android"
	package="org.golang.todo.caddy"
	android:versionCode="1"
	android:versionName="1.0">

	<uses-permission android:name="android.permission.INTERNET" />

	<application
		android:label="Caddy"
		android:debuggable="true"
		android:label="@string/app_name">
	<activity android:name="org.golang.app.GoNativeActivity"
		android:label="Caddy"
		android:configChanges="orientation|keyboardHidden">
		<meta-data android:name="android.app.lib_name" android:value="caddy" />
		<intent-filter>
			<action android:name="android.intent.action.MAIN" />
			<category android:name="android.intent.category.LAUNCHER" />
		</intent-filter>
	</activity>
	</application>
</manifest>
```

Run `gomobile install -target android github.com/mholt/caddy/caddy`. If your phone is plugged in with Developer USB Debugging enabled, Caddy will be installed to your phone as a native app. By running the app, Caddy serves the current directory on port 2015, but the response is 403 Forbidden. This is not useful, and needs some work to actually give it a practical Caddyfile. But it's a start. (Any takers?)