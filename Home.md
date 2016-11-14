Welcome to the WaitForWebAccessToLocalhost wiki!

The OS X core view class to embed web content in an app is [WebView](https://developer.apple.com/reference/webkit/webview). The code to show the content of a website is the following: 

`@IBOutlet weak var myWebView: WebView!;
let urlString = "http://localhost:8042";
myWebView.mainFrame.load(URLRequest(url: URL(string: urlString)!));` 

If the local webserver is not running, the connection fails without an error message.

The present script test the availability of the server before loading the webview. This demo appmuses the following swift files: 
* AppDelegate.swift
* ViewController.swift
* LocalHost.swift
The ViewController class handles the user interface with two @IBoutlets for a TextView and a WebView. Two @IBActions buttons start the connection with a configurable timer and without doing a test.

 

 
