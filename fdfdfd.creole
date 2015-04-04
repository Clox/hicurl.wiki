<div id="left"><div id="menu">[<span>Overview</span>](index.html "Overview")<div id="elements">
### Classes

*   [Hicurl](class-Hicurl.html)

### Interfaces

*   [Hicurl](class-Hicurl.html)

</div></div></div><div id="right"><div id="rightInner"><form id="search"><input type="hidden" name="cx" value=""><input type="hidden" name="ie" value="UTF-8"><input type="text" name="q" class="text ac_input" placeholder="Search" autocomplete="off"></form><div id="navigation">
*   [<span>Overview</span>](index.html "Overview")
*   <span>Class</span>

</div><div id="content" class="class">
# Class Hicurl

<div class="description">

A class that simplifies URL requests. Rather than working with CURL and its settings directly this class maks it easy by using simple syntax for the most common settings. But more importantly this class also allows for easily saving the history of the requests&responses with their contens/headers.

</div><div class="info">**Located at**[hicurl.php](source-class-Hicurl.html#2-500 "Go to source code")  
</div><table class="summary methods" id="methods"><caption class="switchable" title="Switch between natural and alphabetical order">Methods summary</caption><tbody><tr data-order="__construct" id="___construct" data-order-natural="000"><td class="attributes">`
			 public 

			`</td><td class="name"><div>[#](#___construct)`[__construct](source-class-Hicurl.html#31-36 "Go to source code")( <span><var>$settings</var> = []</span> )`</div></td></tr><tr data-order="settings" id="_settings" data-order-natural="001"><td class="attributes">`
			 public 

			array

			`</td><td class="name"><div>[#](#_settings)`[settings](source-class-Hicurl.html#38-100 "Go to source code")( <span>array|null<var>$settings</var> =<span class="php-keyword1">null</span></span> )`<div class="description detailed hidden" style="display: block;">
#### Parameters

<div class="list"><dl><dt><var>$settings</var></dt><dd>

If this argument is ommited then no settings are changed, and the method only returns the current settings. Otherwise an array with a combination of the following settings should be passed:

<

ul>

*   'maxFruitlessRetries' int Defaults to 40\. Max amount of retries before a load-function gives up. For loadSingle this is simply the number of retries for that url. For loadMulti it is the max number of consecutive retries for the same group of requests.*   'fruitlessPassDelay' int Defaults to 10\. Number of seconds that the script should sleep for when for singleLoad a request fails, or for multiLoad a whole group fails.*   'maxRequestsPerPass' int Defaults to 100\. Used for loadMulti(). If the number of urls passed to loadMulti() is less than this value then it will be split into groups at the size of this.*   'cookie' string If this is set to a path to a file then cookies will be saved to that file, and those cookies will also be sent on each request. Ex: dirname(**FILE**).'/cookie.txt*   'retryOnNull' boolean If true then load-calls will retry requests when response-content is null.*   'retryOnIncompleteHTML' boolean if true then load-calls will retry requests when response doesn't end with a HTML closing tag (That is "&lt/html&gt") with possible following whitespace.*   'xpathValidate' array|array[]|boolean Setting for doing xpath-validation. It expects an xpath-object in the following format:  
    ['expression'=>string,'error'=>string,'compare'=>string]
    *   'expression' string simply be an xpath-string
    *   'error' string optional description of the error if it fails
    *   'compare' string An optional string specifying comparison-condition(s) the fetched value needs to meet. Normally with xpath one could do something like '//*[@id="myNumer"]/span>5' but php's xpath doesn't support such operations, and can only return nodes, not booleans. If any of them fail then the request is considered failed and will be retried if it's allowed. Some example values:
        *   'x>5' - The value needs to be higher than 5
        *   'x<=8.5' - The value needs to be lower or equal to 8.5
        *   'x==99' - The value needs to be 99
        *   'x>5&&x<10' - The value needs to be between 5 and 10This will also cause a DOMXPath-object of the name "domXpath" to be returned by the load-call, so that the same page doesn't have to be parsed twice if some xpath-work has to be done after retrieval&validation of the page. The value of true may also be passed which will make the xpath-object appear in the returned array, but no xpaths will be evaluated. If no compare-value is passed the xpath-validation will succeed as long as it matches as least 1 node. Also, rather than passing one of these xpath-objects, an array of them may be passed.*   'postHeaders' array An array of headers that will be sent on POST-requests.*   'getHeaders' array An array of headers that will be sent on GET-requests*   'history' string Enables saving contents/headers of request&responses in a file for later viewing. The value should be a path to a history-file. If it doesn't yet exist it will be created, else it will be appended to. For on the structure of history-files writeHistory()</dd></dl></div>
#### Returns

<div class="list">array  
The resulted settings</div>
#### Var

<div class="list">

mixed[] This method is used for changing settings after having constructed an instance. The settings passed to this method will be merged with the current settings. To remove a setting, set it to null. Besides calling this method the settings can also temporarily be changed during one load-call by passing the settings there as an argument, same merge-rules apply.

</div></div></div></td></tr><tr data-order="loadSingle" id="_loadSingle" data-order-natural="002"><td class="attributes">`
			 public 

			`</td><td class="name"><div>[#](#_loadSingle)`[loadSingle](source-class-Hicurl.html#194-207 "Go to source code")( <span><var>$url</var></span>, <span><var>$formdata</var> =<span class="php-keyword1">null</span></span>, <span><var>$settings</var> = []</span>, <span><var>$history</var> = []</span> )`</div></td></tr><tr data-order="loadSingleStatic" id="_loadSingleStatic" data-order-natural="003"><td class="attributes">`
			 public static

			`</td><td class="name"><div>[#](#_loadSingleStatic)`[loadSingleStatic](source-class-Hicurl.html#236-239 "Go to source code")( <span><var>$url</var></span>, <span><var>$formdata</var> =<span class="php-keyword1">null</span></span>, <span><var>$settings</var> = []</span>, <span><var>$history</var> = []</span> )`</div></td></tr><tr data-order="compileHistory" id="_compileHistory" data-order-natural="004"><td class="attributes">`
			 public 

			`</td><td class="name"><div>[#](#_compileHistory)`[compileHistory](source-class-Hicurl.html#371-378 "Go to source code")( <span><var>$historyOutput</var> =<span class="php-keyword1">null</span></span>, <span><var>$customData</var> =<span class="php-keyword1">null</span></span> )`</div></td></tr><tr data-order="compileHistoryStatic" id="_compileHistoryStatic" data-order-natural="005"><td class="attributes">`
			 public static

			`</td><td class="name"><div>[#](#_compileHistoryStatic)`[compileHistoryStatic](source-class-Hicurl.html#391-411 "Go to source code")( <span><var>$historyInput</var></span>, <span><var>$historyOutput</var> =<span class="php-keyword1">null</span></span>, <span><var>$customData</var> =<span class="php-keyword1">null</span></span> )`</div></td></tr><tr data-order="serveHistory" id="_serveHistory" data-order-natural="006"><td class="attributes">`
			 public static

			`</td><td class="name"><div>[#](#_serveHistory)`[serveHistory](source-class-Hicurl.html#477-499 "Go to source code")( <span>string<var>$historyPath</var></span> )`<div class="description detailed hidden">
#### Parameters

<div class="list"><dl><dt><var>$historyPath</var></dt></dl></div></div></div></td></tr></tbody></table><table class="summary properties" id="properties"><caption class="switchable" title="Switch between natural and alphabetical order">Properties summary</caption><tbody><tr data-order="defaultSettings" id="$defaultSettings" data-order-natural="007"><td class="attributes">`
			public static 
			array
		`</td><td class="name">[<var>$defaultSettings</var>](source-class-Hicurl.html#21-27 "Go to source code")</td><td class="value"><div>[#](#$defaultSettings)`[
    <span class="php-quote">'maxFruitlessRetries'</span>=><span class="php-num">40</span>,
    <span class="php-quote">'fruitlessPassDelay'</span>=><span class="php-num">10</span>,
    <span class="php-quote">'maxRequestsPerPass'</span>=><span class="php-num">100</span>,
    <span class="php-quote">'retryOnNull'</span>=><span class="php-keyword1">true</span>,
    <span class="php-quote">'retryOnIncompleteHTML'</span>=><span class="php-keyword1">true</span>
]`</div></td></tr></tbody></table></div><div id="footer">API documentation generated by[ApiGen](http://apigen.org)</div></div></div>