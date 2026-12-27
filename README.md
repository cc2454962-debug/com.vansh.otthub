# com.vansh.otthub
My VANSH OTT HUB Website
android.webkit.WebView webview1 =
    new android.webkit.WebView(this);

setContentView(webview1);

webview1.getSettings().setJavaScriptEnabled(true);
webview1.getSettings().setDomStorageEnabled(true);
webview1.getSettings().setLoadWithOverviewMode(true);
webview1.getSettings().setUseWideViewPort(true);

webview1.setWebViewClient(
    new android.webkit.WebViewClient()
);

webview1.setWebChromeClient(
    new android.webkit.WebChromeClient()
);

webview1.loadUrl(
    "https://vansh-ott-hub.base44.app/"
);if (webview1.canGoBack()) {
    webview1.goBack();
} else {
    finish();
}
