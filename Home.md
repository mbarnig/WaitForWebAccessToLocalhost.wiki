Welcome to the WaitForWebAccessToLocalhost wiki!

The OS X core view class to embed web content in an app is [WebView](https://developer.apple.com/reference/webkit/webview). The code to show the content of a website is the following: 

`@IBOutlet weak var myWebView: WebView!;
let urlString = "http://localhost:8042";
myWebView.mainFrame.load(URLRequest(url: URL(string: urlString)!));` 
 
