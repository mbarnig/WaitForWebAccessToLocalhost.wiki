Welcome to the WaitForWebAccessToLocalhost wiki!

The OS X core view class to embed web content in an app is [WebView](https://developer.apple.com/reference/webkit/webview). The code to show the content of a website is the following: 

`@IBOutlet weak var myWebView: WebView!;
let urlString = "http://localhost:8042";
myWebView.mainFrame.load(URLRequest(url: URL(string: urlString)!));` 

If the local webserver is not running, the connection fails without an error message.

The present script test the availability of the server before loading the webview. This demo app uses the following swift files: 
* AppDelegate.swift
* ViewController.swift
* LocalHost.swift

The ViewController class handles the user interface with two @IBoutlets for a TextView and a WebView. Two @IBActions buttons start the connection with a configurable timer (func startConnection) and without doing a test (func startWithoutTest). Notifications are used to display the web-content if the tests are successful (func startWeb) and to show the related info-messages (func output). The notifications ([NotificationCenter.default.addObserver](https://developer.apple.com/reference/foundation/nsnotificationcenter)) are handled by the "viewDidLoad" override function.

The main class is LocalHost.swift. Three methods are used:
* webGet()
* waitOneSecond()
* doItAgain()

The webGET function uses an [URLSession](https://developer.apple.com/reference/foundation/urlsession) class to request an URL. If the server doesn't answer, the app waits one second (func waitOneSecond) and repeats the connection trial with webGET, via the function doItAgain().

Errors, progress and success messages are notified with a NotificationCenter.default.post method to the ViewController.


 

 