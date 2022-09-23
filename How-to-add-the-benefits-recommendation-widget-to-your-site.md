There are two parts to the benefits recommendation widget:

- The custom element HTML tag
- The javascript

The custom element HTML should be placed wherever in your page you want the widget to appear. It will size itself appropriately and inherit your fonts and basic site styles.

1. If you want you can place both the component and the javascript together:
	
	```
	<code for widget here />
	<script type="module" src="wherever we keep the js"></script>
	```

2. If you have a js build system and want to include our javascript in that bundle you can do so via:
	
	```
	npm install @cagov/benefits-recommendation-widget
	```
	
	```
	import @cagov/benefits-recommendation-widget
	```
	
	Then when you place only the custom element HTML tag in your page where you want it to appear:
	
	```
	<code for widget here />
	```
