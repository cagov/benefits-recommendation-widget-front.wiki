There are two parts to the benefits recommendation widget:

- The custom element HTML tag
- The javascript

The custom element HTML should be placed wherever in your page you want the widget to appear. It will size itself appropriately and inherit your fonts and basic site styles.

The javascript is small (xkb) and designed not to interfere with any page rendering activity. It will wait for all other page activity to complete then load and render itself.

1. If you want you can place both the component and the javascript together:
	
```
<cagov-benefits-recs language="en-US"></cagov-benefits-recs>
<script type="module" async defer src="https://d10ygj8d5tvdkv.cloudfront.net/index.js"></script>
```

The language parameter is optional, it will default to US English and will also detect the language of page it is presented on to provide an appropriately translated version.

2. If you have a js build system and want to include our javascript in that bundle you can do so via:
	
	```
	npm install @cagov/benefits-recommendation-widget
	```
	
	```
	import @cagov/benefits-recommendation-widget
	```
	
	Then when you place only the custom element HTML tag in your page where you want it to appear:
	
```
<cagov-benefits-recs language="en-US"></cagov-benefits-recs>
```
