# Making Requests in android app

First of all, you'll need to clone the repository https://github.com/jvmaia/volley, and enter the repository, in the repository folder you'll generate the volley's jar with the command `./gradlew build` this will take a few minutes.

```bash
git clone https://github.com/jvmaia/volley
cd volley
./gradlew build
```
The jar file generated will be in the directory `build/intermediates/bundles/release`, named as `classes.jar`.

### The app

Now we are ready to create the app, generate it with the cookiecutter as in the Hello World tutorial and enter the folder, you'll see the folder libs/ it exists for you put any android lib in, so copy the jar file generated and paste in that folder, I prefer you rename the file from `classes.jar` to `volley.jar`, just for organization.

We start importing what will be used from the volley lib, add this imports:
  * `from com.android.volley import Request`, used for select the method of request
  * `from com.android.volley import toolbox`, used for everything, this class have almost everything
  * `from com.android.volley.toolbox import Volley`, used for create the requests queue

We need two classes for making a request, this classes are reponsibles for delivery to you the result of your requests, be it success or error. The OnResponse class:

```python
class OnResponse(implements=com.android.volley.Response[Listener]):
  def __init__(self, callback, *args, **kwargs):
    self.callback = callback
    self.args = args
    self.kwargs = kwargs

  def onResponse(self, response: java.lang.Object) -> void:
    self.callback(*self.args, **self.kwargs, response=response)
```

And the onError class:
```python
class OnError(implements=com.android.volley.Response[ErrorListener]) -> void:
  def __init__(self, callback, *args, **kwargs):
    self.callback = callback
    self.args = args
    self.kwargs = kwargs

  def onErrorResponse(self, error: com.android.volley.VolleyError) -> void:
    self.callback(*self.args, **self.kwargs, error=error)
```

We need to create the queue of requests, put this line in the __init__ of the MainApp class:
```python
self.queue = Volley.newRequestQueue(self._activity)
```
In the onCreate method we'll show the response from a request, so create the TextView for it and add to the Linear Layout.
```python
vlayout = LinearLayout(self._activity)
vlayout.setOrientation(LinearLayout.VERTICAL)

self.response_text = TextView(self._activity)
self.response_text.setText('Loading request...')
vlayout.addView(self.response_text)

self._activity.setContentView(vlayout)
```

And now we finally create the request with and add it to the queue create in the __init__ method, when you use the stringRequest the lib automatically understand this as a GET request:
```python
url = 'https://google.com' # the url doesn't matter it's just a test
stringRequest = toolbox.StringRequest(
  url,
  OnResponse(self.listener),
  OnError(self.listener_error)
)
self.queue.add(stringRequest)
```

Do you see that we instance the OnResponse and the OnError classes with methods that we don't have? Let's create its. The method self.listener will say to our application what to do when receive a response.
```python
def listener(self, response):
  response = str(response)
  self.response_text.setText('The response is: ' + response[0:501])
```

And the method self.listener_error will say to our application what to do when receive an error:
```python
def listener_error(self, error):
  self.response_text.setText('Request failed, error: ' + error.getMessage())
```

Now run `python setup.py android` we have a one more thing to do before test the app. That command generated a folder called android with our application, open the file android/AndroidManifest.xml, you'll see something like this:
```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.appname">
    <application
        android:allowBackup="true"
        android:label="@string/app_name"
        android:icon="@drawable/icon">
        <activity
            android:name="android.AppName"
            android:label="@string/app_name"
            android:theme="@style/SplashTheme">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
        <activity
            android:name="android.PythonActivity"
            android:configChanges="orientation|keyboardHidden|screenSize"
            android:theme="@style/AppTheme"/>
    </application>
</manifest>
```

Our application doesn't have the permission to make requests, add this line after the manifest tag:
```xml
<uses-permission android:name="android.permission.INTERNET"/>
```

Our app is ready, run it with: `python setup.py android --start` without replace the directory named 'android'. You'll see something like this:

![Requests App Screenshot](https://i.imgur.com/tyVDjBm.png)
