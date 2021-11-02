These are the available functions in the Selenium script fixture:

## Element Actions

||Click Element 
--|:--
Description:|Click a specific element
In:|element locator
Out:|whether clicking succeeded (true/false)
Example(s):|\| click element \| `PartialLinkText:Standards View` \|<br/>\| click element \| `XPath://a[contains(.,'FAQ')]`   \|<br/>\| click element \| `id:mp1_0_0_ICON`                \|

||Click Element If Visible
--|:--
Description:|Click a specific element if it is visible, ignore if not
In:|element locator
Out:|true if successful click, null if not
Example(s):|\| click element \| `CssSelector: .optanon-button-allow` \| if visible \|

||Deselect Option In Element
--|:--
Description:|Deselect an option in a select element
In:|option to deselect, locator	true
Example(s):|\| Deselect option \| `text:option 1` \| in element \| `multiselect` \|<br/>\| Deselect option \| `value:option1` \| in element \| `multiselect` \|<br/>\| Deselect option \| `index:2`       \| in element \| `multiselect` \| 
Note(s):|Format for option: as locator, with methods `text`, `value` or `index` (0 based)

||Drag Element And Drop At
--|:--
Description:|Drag an element to an X,Y location. 
In:|element locators for the element dragged, drop location (x, y coordinates in pixels)
Out:|success? (true/false)
Example(s):|\| drag element \| `boxA` \| and drop at \| `150, 100` \| 
Note:|only works on mobile platforms

||Drag Element And Drop On Element [In Driver]
--|:--
Description:|Drag an element and drop it onto another element, With In Driver: drop onto an element in another driver.
In:|element locators for the element dragged and the element dropped onto, [driver ID] 
Out:|whether the close succeeded (true/false)
Example(s):|\| drag element \| `boxA` \| and drop on element \| `container1` \| 

||Move To Element
--|:--
Description:|Move the cursor to a certain element
In:|element locator
Out:|whether or not the operation was successful (true/false)
Example(s):|\| move to element \| `CssSelector : div.div1` \|

||Right Click Element
--|:--
Description:|Right click an element (a.k.a. context click)
In:| element locator 
Out:|whether the close succeeded (true/false)
Example(s):|\| Right click element \| `id:text1` \| 

||Scroll To Element
--|:--
Description:|Scroll to an element. Intended for mobile devices. Ignores direction with browsers (using Move To Element instead)
In:|`Up`/`Down`/`Left`/`Right`/`FromTop`, Element locator	
Out:|success? (true/false)
Example(s):|\| Scroll \| `Down` \| To Element \| `id:TestBox` \| 

||Select Option In Element
--|:--
Description:|Select an option in a select element
In:|option to select, locator
Out:|true
Example(s):|\| Select option \| `text:option 1` \| in element \| `multiselect` \|<br/>\| Select option \| `value:option1` \| in element \| `multiselect` \|<br/>\| Select option \| `index:2`       \| in element \| `multiselect` \| 
Note(s):|Format for option: as locator, with methods `text` , `value` or `index` (0 based integer)

||Send Keys [To Element][If Type Is]
--|:--
Description:|Emulate typing keys into an element, or to the active element if To Element not specified.
In:|keys to send [, element locator [, type attribute value] ]
Out:|true if successful, false if not.  If `If Type Is` is used, true is returned if the type is not equal to the specified type.
Example(s):|\| send keys \| `^ac^{DEL}text` \| to element \| `myText` \| <br/>\| send keys \| `2014-02` \| to element \| `myMonth` \| if type is \| `text` \|<br/>\| send keys \| `2{TAB}2014` \| to element \| `myMonth` \| if type is \| `month` \|
Note(s):|See [References - Keys](3-Reference-Locators-Browsers-And-Keys) for a description of the format for the keys to send. <br/>`If Type Is` extension is intended to be used for input elements that are potentially unknown by browsers (e.g. date, time) and for which a fall back to basic text elements may be done. 

||Set Attribute Of Element To
--|:--
Description:|Set an attribute value of a certain element
In:|attribute name, element locator, attribute value
Out:|true if successful, false if not
Example(s):|\| set attribute \|` src` \| of element \| `myImage` \| to \| `home.jpg` \| 
Note(s):|Uses JavaScript as native Selenium doesn’t support this (since you would normally not be able to do this via the web interface).

||Set Element Checked
--|:--
Description:|Check an element (i.e. select it if it was not already selected)
In:|-
Out:|success? (true/false)
Example(s):|\| ensure \| set element \| `name:checkbox1` \| checked \|

||Set Element To
--|:--
Description:|Sets the value of a certain element (via SendKeys)
In:|element locator, new value
Out:|whether or not the operation succeeded (true/false)
Example(s):|\| ensure \| set element \| `name:q` \| to \| `FitNesse` \|

||Set Element Unchecked
--|:--
Description:|Uncheck an element (i.e. deselect it if it was not already selected)
In:|-
Out:|success? (true/false)
Example(s):|\| ensure \| set element \| `name:checkbox1` \| unchecked \|

||Set Text In Element To
--|:--
Description:|Set the innerHTML of a certain element (via JavaScript). Overwrites all content or other elements that may be in there.
In:|element locator, text to set
Out:|true if succeeded, false if not
Example(s):|\| set text in element \| `tagname:div` \| to \| `New Text` \|

||Submit Element
--|:--
Description:|Submit a form via an element
In:| element locator
Out:|true if successful, false if not
Example(s):|\| submit \| element \| `name:file` \| 

||Tap Element
--|:--
Description:|Single tap an element (mobile only)
In:| frame locator
Out:|success? (true/false)
Example(s):|\| tap element \| `id:button` \| 

||Upload File In Element
--|:--
Description:|Upload a file into an element suited for that.
In:| file name, element locator
Out:|true if succeeded, false if not.
Example(s):|\| upload file \| `uploadTestFile.txt` \| in element \| `name:fileToUpload` |

## Element Inquiry

||All Options Of Element By
--|:--
Description:|Return a list of all options in a select element
In:|element locator, method (`text`, `value`)
Out:|list of options
Example(s):|\| check \| all options of element \| `dropdown` \| by\ \| `text` \| `[item 1, item 2]` \|<br/>\| check \| all options of element \| `dropdown` \| by \| `value` \| `[item1, item2]` \|

||Attribute Of Element
--|:--
Description:|Return an attribute value of a certain element
In:|attribute name, element locator
Out:|attribute value
Example(s):|\| show \| attribute \| `href` \| of element \| `CssSelector : a.link` \| 

||Css Property Of  Element
--|:--
Description:|Return a CSS property of a certain element
In:|CSS property, element locator
Out:|CSS property value
Example(s):|\| check \| Css Property \| `color` \| of element \| `status` \| \| 

||Double Click Element
--|:--
Description:|Double click an element
In:| element locator 
Out:|whether the close succeeded (true/false)
Example(s):|\| double click element \| `id:paragraph` \| 

||Element Exists
--|:--
Description:|Returns whether a certain element exists on the page
In:|Element Locator
Out:|whether the element is present (true/false)
Example(s):|\| element \| `firstName` \| exists \|

||Element Has Attribute
--|:--
Description:|Returns whether a certain element has the specified attribute
In:|Element Locator, attribute name
Out:|whether the element is has the attribute
Example(s):|\| element \| `checkbox` \| has attribute \| `checked` \|

||Element Is Checked
--|:--
Description:|Returns whether the element is selected/checked
In:|Element Locator
Out:|whether the element is checked ( true/ false)
Example(s):|\| ensure \| element \| `submitButton` \| is checked \|

||Element Is Clickable
--|:--
Description:|Returns whether a certain element can be clicked (i.e. is enabled and displayed)
In:|Element Locator
Out:|whether the element can be clicked ( true/ false)
Example(s):|\| ensure \| element \| `submitButton` \| is clickable \|

||Element Is Visible
--|:--
Description:|Returns whether a certain element is visible on the page
In:|Element Locator
Out:|whether the element is visible ( true/ false)
Example(s):|\| ensure \| element \| `popupDialog` \| is visible \|

||Selected Option In Element [By]
--|:--
Description:|Returns the selected option for single-select elements, or the first selected option for multi-select elements
In:|element locator [, method]
Out:|the selected element (null if nothing selected)
Example(s):|\| check \| selected option in element \| `single-select` \| `item` \|
Note(s):|Method can be `text` or `value`, to return visible text or value, respectively. Default is text.

||Selected Options In Element [By]
--|:--
Description:|Returns all selected options for select elements
In:|element locator [, method]
Out:|a list of selected elements (empty list if nothing selected)
Example(s):|\| check \| selected options in element \| `multi-select` \| `[item 1, item 2]` \|<br/>\| check \| selected options of element \| `multi-select` \| by \| `value` \| `[item1, item2]` \|
Note(s):|Method can be `text` or `value`, to return visible text or value, respectively. Default is text.

||Text In Element
--|:--
Description:|Return the text of a certain element  
In:|element locator
Out:|text value of the element
Example(s):|\| show \| text in element \| `CssSelector : div.div1 b` \| 

||Text In Element Matches
--|:--
Description:|Check if the text in a certain element matches a regular expression  
In:| element locator, regex pattern
Out:|true if found, false if not
Example(s):|\| ensure \| text in element \| `name:title` \| matches \| `Dashboard` \|

||Wait For Element
--|:--
Description:|Waits for an element to be present on the page
In:| element locator 
Out:|whether or not the text was found (true/false)
Example(s):|\| Wait For Element \| `CssSelector : #searchSource` \| 

||Wait Until Element Does Not Exist
--|:--
Description:|Wait until an element does not exist on the page (e.g. got deleted)
In:| element locator 
Out:|true if not existing before the timeout, false if keeps existing.
Example(s):|\| ensure \| wait until element \| `id:popup`  \| does not exist \|

||Wait Until Element Is Clickable
--|:--
Description:|Wait until an element is clickable on the page
In:| element locator 
Out:|true if found before the timeout, false if not.
Example(s):|\| ensure \| wait until element \| `tagname: button` \| is clickable \|

||Wait Until Element Is Invisible
--|:--
Description:|Wait until an element is invisible on the page
In:| element locator 
Out:|true if it was invisible before the timeout, false if not.
Example(s):|\| wait until element \| `myDialog` \| is invisible \|

||Wait Until Element Is Not Clickable
--|:--
Description:|Wait until an element is not clickable on the page
In:| element locator 
Out:|true if not clickable before the timeout, false if clickable.
Example(s):|\| ensure \| wait until element \| `tagname: button` \| is clickable \|

||Wait Until Element Is Visible
--|:--
Description:|Wait until an element is visible on the page
In:| element locator 
Out:|true if it was visible before the timeout, false if not.
Example(s):|\| wait until element \| `myDialog` \| is visible \|

||Wait Until Text In Element Matches
--|:--
Description:|Wait until the text in an element matches the regular expression provided
In:|element locator, regular expression to match
Out:|whether a match was found before the timeout (true/false)
Example(s):|\| wait until element \| `myDialog` \| is visible \|

## Page Handling

||Close Page
--|:--
Description:|Closes the current browser page. Does not close the browser itself. 
In:| -
Out:|whether the close succeeded (true/false)
Example(s):|\| close page \| 

||Length Of Page Source
--|:--
Description:|Return the length of the HTML source
In:|-
Out:|  number of characters in the HTML source
Example(s):|\| check \| length of html source \| `>100` \|

||Page Source
--|:--
Description:|Return the page source of the current page in context
In:|-
Out:|page source in the current context
Example(s):|\| show \| page source \|

||Press Key Code
--|:--
Description:|Press a key on an Android via a keycode (number or field name). Returns false if not run on an Android or the keycode is not recognized
In:|key code	Success? (true/false)
Example(s):|\| press key code \| `home` \|

||Reload Page
--|:--
Description:|Reload the current page
In:|-
Out:|success? (true/false)
Example(s):|\| Reload page \| 

||Screenshot
--|:--
Description:|Take a screenshot 
In:| - 
Out:|rendered image in <img> tag
Example(s):|\| Show \| Screenshot \| 
Note(s):|When using from FitNesse running as a service, this may return a black square (no interaction with the desktop)

||Screenshot Object
--|:--
Description:|Take a screenshot 
In:| - 
Out:|object which can be assigned to a symbol
Example(s):|\| `$screenshot=` \| Screenshot Object \| 
Note(s):|When using from FitNesse running as a service, this may return a black square

||Scroll
--|:--
Description:|Scroll in a direction. Implemented as a swipe on mobile devices. 
In:| `Up`/`Down`/`Left`/`Right`
Out:|success? (true/false)
Example(s):|\| Scroll \| `Right` \| 

||Switch To Default Context
--|:--
Description:|Switch to the root html context (i.e. leave frame context)
In:| -
Out:|true if successful, false if not
Example(s):|\| switch to default context \| 

||Switch To Frame
--|:--
Description:|Switch context to a frame in the current html page
In:| frame locator
Out:|true if successful, false if not
Example(s):|\| switch to frame \| `iframe1` \| 

||Text Exists [Ignoring Case]
--|:--
Description:|Check whether a certain text exists on the page. Case insensitive search 
In:| text to search for 
Out:|true if found on the page, false if not
Example(s):|\| ensure \| text \| `Software Engineering` \| exists \|<br/>\| ensure \| text \| `software engineering` \| exists ignoring case \|  

||Title
--|:--
Description:|Get the title of the current page
In:| -
Out:|page title, empty string if no page loaded
Example(s):|\| check \| Title \| `=~/(?i)(Cheese) – Google/` \|

||Url
--|:--
Description:|Return the URL of the current page
In:| -
Out:|URL, or null if no page loaded
Example(s):|\| show \| Url \|

||Wait For Page Source to Change 
--|:--
Description:|Wait for the page source to change. Can happen with dynamic pages
In:|-
Out:|Whether page has changed before the timeout (true/false)
Example(s):|\| Wait For Page Source to Change \|

||Wait For Page To Load 
--|:--
Description:|Waits for a page to load, using default timeout
In:|-
Out:|Whether page loading succeeded (true/false)
Example(s):|\| ensure \| Wait For Page To Load \|

||Wait For Text [ Ignoring Case ]
--|:--
Description:|Waits for a certain text to be present (case sensitive search). Case insensitive search
In:|text to search 
Out:|whether or not the text was found (true/false)
Example(s):|\| wait for text \| `I am watching` \|<br/>| wait for text \| `I am watching` \| ignoring case \|

||Wait Until Page Source Is Larger Than 
--|:--
Description:|Wait until the page source has the specified minimum length. Useful when pages are built up dynamically and asynchronously.
In:| the minimum page size in characters 
Out:|whether or not the page source has the minimum length before timeout (true/false)
Example(s):|\| Wait Until Page Source Is Larger Than \| `100` \| 

||Wait Until Title Matches
--|:--
Description:|Wait for a title to appear, using a regular expression to search
In:| regular expression to match 
Out:|true if match was found before the timeout, false if not.
Example(s):|\| wait until title matches \| `^(?i)(Cheese)` \|

## Sesssion handling

||Close 
--|:--
Description:|Closes this browser session
In:| -
Out:|whether the close succeeded (true/false)
Example(s):|\| close \| 

||Current Window Name
--|:--
Description:|Return the internal name (handle) of the current browser window. This can be used later in a `Select Window` command.
In:|-
Out:|window handle
Example(s):|\| `$mainWindow=` \| current window name \| 

||Default Search Method
--|:--
Description:|Get/Set default search method for finding elements
In:|search method
Out:|true
Example(s):|\| Set Default Search Method \| `id` \| 
Allowed values:|see [element locators](3-Reference-Locators-Browsers-And-Keys)

||Driver ID
--|:--
Description:|Return the ID of the current driver
In:|-
Out:|the ID
Example(s):|\| `$driver=` \| Driver ID \|
Note(s):|Can be used when using multiple browser windows, e.g. for cross-window drag/drop.

||Exception On Deprecated Functions
--|:--
Description:|If set to true, the use of a deprecated function will cause a warning exception. If false, it won’t. Default is false. 
In:|true/false
Out:|-
Example(s):|\| Set Exception for Deprecated Functions \| `true` \|

||Implicit Wait Seconds
--|:--
Description:|Set the number of seconds for implicit wait (0 = disable)
In: number of seconds	
Example(s):|\| Implicit wait \| `5` \| seconds \|

||Integrated authentication domain
--|:--
Description:|Set the domain where integrated authentication is attempted (used by Firefox)
In: domain name	
Example(s):|\| Integrated authentication domain \| `mydomain.com` \|

||New Browser 
--|:--
Description:|Creates a new browser instance and makes it current. Returns an ID. For browser names see [Reference: Locators](3-Reference-Locators-Browsers-And-Keys)
In:|browser name
Out:|the ID of the browser session
Example(s):|\| `$Id=` \| new browser \| `Chrome Headless` \|

||New Remote Browser At Address [With Capabilities]
--|:--
Description:|Specifies that the test will be run at a remote Selenium server. Returns the driver ID. For browser names see [Reference: Locators](3-Reference-Locators-Browsers-And-Keys)
In:|browser name, remote Selenium URL [, capabilities list]
Out:|the ID of the browser session
Example(s):|\| `$Id=` \| new browser \| `Chrome Headless` \| at address \| `http://machine:6667` \|

||Open 
--|:--
Description:|Opens the specified URL in the browser and wait for it to load
In:|URL of page to be opened
Out:|succeeded? (true/false)
Example(s):|\| open \| `https://www.google.com` \|

||Page Count 
--|:--
Description:|Returns the number of open pages (tabs, newly opened windows) for this browser instance.
In:|-
Out:|Number of open pages (integer)
Example(s):|\| ensure \| Protected Modes Are Equal \|

||Protected Modes Are 
--|:--
Description:|Check if Protected Mode for all security zones have the same value, and throw a `StopTestException` if not. If `OFF`, then all must be off, if `ON`, all must be on. `EQUAL` requires all values to be the same (all ON or all OFF).
In:|`ON`, `OFF` or `EQUAL`
Out:|True if protected mode for all zones meets the criterion
Example(s):|\| ensure \| Protected Modes Are \| `Equal` \|
Note(s):|Internet Explorer requires these values to be all the same for Webdriver to operate properly

||Reset Timeout
--|:--
Description:|Resets the timeout to the default value (3 seconds)
In:|-
Out:|-
Example(s):|\| reset timeout \|

||Search Delimiter
--|:--
Description:|Get or set the delimiter for method and locator in element searches (default is ‘:’)
In:| delimiter character (set)
Out:|delimiter character (get)
Example(s):|\| Search Delimiter \| `:` \| 

||Select Window
--|:--
Description:|Selects a window using a window handle (which was returned using Wait For New Window Name or Current Window Name). If no handle is specified, it will select the window that was used for the Open command.
In:|[window handle]
Out:|whether or not the selection was successful (true/false)
Example(s):|\| select window \| `$handle` \|

||Set Browser
--|:--
Description:|Sets the browser to be used for the web tests
In:|local browser name
Out:| whether or not the operation succeeded (true/false)
Example(s):|\| ensure \| set browser \| `chrome` \|<br/>\| ensure \| set browser \| `internet explorer` \|<br/>
Note(s):|This command will raise a `StopTestException` in case it was unable to identify the right browser, which will cause FitNesse to stop processing the rest of the test

||Set Driver
--|:--
Description:|Set the current browser driver using its ID (returned earlier by New Browser)
In:|session ID
Out:|whether or not the operation succeeded (true/false)
Example(s):|\| set driver \| `$id` \|

||Set Proxy Type
--|:--
Description:|Sets the http and SSL proxy for the test  
In:|proxy type (AutoDetect, Direct, System)
Out:|whether or not the operation succeeded (true/false)
Example(s):|\| set proxy type \| `Direct` \|
Note(s):|This is a system wide setting, so coordinate carefully and revert to original values after the test.

||Set Proxy Type Value
--|:--
Description:|Sets the http and SSL proxy for the test  
In:|proxy type (`ProxyAutoConfigure`, `Manual`) and value to set.
Out:|whether or not the operation succeeded (true/false)
Example(s):|\| set proxy type \| `Manual` \| value \| `http://proxy:8080` \|
Note(s):|This is a system wide setting, so coordinate carefully and revert to original values after the test.

||Set Remote Browser At Address [With Capabilities]
--|:--
Description:|Specifies that the test will be run at a remote Selenium server. 
In:|remote browser name, URL of remote Selenium server, [key-value list of capabilities) 
Out:|success?  (true/false)
Example(s):|\| set remote browser \| `chrome` \| at address \| `http://machine:4567` \|
Note(s):|||This command will raise a `StopTestException` in case it was unable to connect to the remote browser. FitNesse will then stop processing the rest of the test case.

||Set Timeout Seconds
--|:--
Description:|Set the default timeout for all wait commands. Default value is 3 seconds
In:| timeout in seconds
Out:|-
Example(s):|\| set timeout \| `7` \| seconds \| 

||Store Window Handles
--|:--
Description:|Stores all the window handles that the browser driver handles, including the main window.
In:| -
Out:|success? (true/false)
Example(s):|\| Store Window Handles \| 

||Version Info
--|:--
Description:|Displays version info of the fixture
In:| `SHORT` \| `EXTENDED` \| `DEFAULT` 
Out:|short, extended or default version info (any other value is interpreted as Default)
Example(s):|\| show \| version info \| `extended` \| 

||Wait For New Window Name
--|:--
Description:After clicking a link that is known to open a new window, wait for that new window to appear
In:|-
Out:|new window handle (to be used for selecting the window)
Example(s):|\| `$window=` \| Wait For New Window Name \|

||Wait Seconds
--|:--
Description:|Wait the specified number of seconds (can use fractions)
In:| number of seconds 
Out:|-
Example(s):|\| Wait \| `3.5` \| seconds \|

||Window Size (Property)
--|:--
Description:|Set or get the size of a browser window (width, height)
In:| location (width x height in pixels)
Out:|success? (true/false)
Example(s):|\| set window size \| `1024 x 768` \|<br/>\| show \| window size \| 

## Scripting and Alerts

||Accept Alert
--|:--
Description:|Accept an alert, confirm or prompt dialog (press OK)
In:|-
Out:|-
Example(s):|\| accept alert \|

||Alert Is Present
--|:--
Description:|Check whether an alert, confirm or prompt box is active
In:|-
Out:|whether or not an alert is present
Example(s):|\| reject \| alert is present \|

||Dismiss Alert
--|:--
Description:|Dismiss an alert, confirm or prompt dialog (press Cancel)
In:|-
Out:|-
Example(s):|\| dismiss alert \|

||Execute [Async] Script
--|:--
Description:|Execute JavaScript (in the browser). If `Async` is used, execute asynchronously
In:|the code to be executed
Out:|output of the script
Example(s):|\| show \| execute script \| `var d=new Date(); return d.getDate();` \|

||Execute Script With Parameters
--|:--
Description:|Execute JavaScript using parameters. If a parameter has a locator format (with colon), then it is substituted by the element.
In:|the script to be executed, array  of parameters to pass
Out:|output of the script
Example(s):|\| execute script \| `arguments[0].innerHTML=arguments[1];` \| with parameters \| `[id:header, New Header Text]` \|

||Execute Script With Plain Parameters
--|:--
Description:|Execute JavaScript using parameters. No substitution of elements is attempted
In:|the script to be executed, array of parameters to pass
Out:|output of the script
Example(s):|\| check \| execute script \| `return arguments[0]+arguments[1];` \| with plain parameters \| `[id:header, 1]` \| `id:header1` \|

||Respond To Alert
--|:--
Description:|Provide a response to a prompt and confirm (press OK)
In:|text to provide to the prompt
Out:|-
Example(s):|\| respond \| `my response` \| to alert \|

||Wait Until Script Returns True
--|:--
Description:|Wait until a called JavaScript function returns a value that is not false or null
In:| script 
Out:|whether the script returns true before the timeout
Example(s):|\| wait until script \| `return true;` \| returns true \|

## Web Storage

||Add To Web Storage
--|:--
Description:|Add a set of key/value pairs to a web store
In:|Dictionary of key/value pairs
Out:|-
Example(s):|\| add to web storage \| `!{city: Rotterdam, country: Netherlands}` \|

||Clear Web Storage
--|:--
Description:|Clear a web store (local or session)
In:|-
Out:|whether it succeeded (fails if no store capability)
Example(s):|\| ensure \| clear web storage \|

||Get From Web Storage
--|:--
Description:|Get a value from a web store (local or session)
In:|key
Out:|value corresponding to the key, or null if not found
Example(s):|\| check \| Get \| `key1` \| from web storage \| `value1` \|

||Get Key Like From Web Storage
--|:--
Description:|Find the first key matching a glob pattern (with *?) from a web store (local or session)
In:|key
Out:|value corresponding to the key, or null if not found
Example(s):|\| check \| Get Key Like \| `testkey*` \| from web storage \| `testkey1` \|

||Set In Web Storage To
--|:--
Description:|Set a key/value pair in a web store 
In:|key, value
Out:|-
Example(s):|\| Set \| `testKey` \| in web storage to \| `testValue` \|
Note(s):|Use Use Web Storage to select either Local or Session storage

||Remove From Web Storage
--|:--
Description:|Remove an item from web storage (local or session) via its key
In:|key
Out:|success? (true/false)
Example(s):|\| ensure \| Remove \| `key1` \| from web storage \|

||Use Web Storage
--|:--
Description:|Select either Local or Session storage (to work on other Web Storage functions)
In:|Local or Session
Out:|-
Example(s):|\| Use \| `Local` \| web Storage \| 

||Web Storage (Property)
--|:--
Description:|Get or Set a Web Store. Clear any existing values beforehand
In:| dictionary of key/value pairs (for set)
Out:|dictionary of key/value pairs (for get)
Example(s):|\| Web Storage \| `!{name:bob, address:here}` \|<br/>\| `$store=` \| Web Storage \|
