The benefits recommendation widget provides a small set of recommended benefits and can be integrated into any site:


<img width="835" alt="Screen Shot 2022-09-28 at 4 37 56 PM" src="https://user-images.githubusercontent.com/353360/192906924-24f1c983-e71c-4087-a26c-86649af5b746.png">


## How to integrate the widget code into your site

There are two parts to the benefits recommendation widget:

- The custom element HTML tag
- The javascript

The custom element HTML should be placed wherever in your page you want the widget to appear. It will size itself appropriately and inherit your fonts and basic site styles.

The javascript is small (xkb) and designed not to interfere with any page rendering activity. It will wait for all other page activity to complete then load and render itself.


## Integration options

You can choose which method you want to use to integrate the widget into your site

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
