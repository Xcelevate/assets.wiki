<html>
<body>
<!--StartFragment--><h1 data-start="367" data-end="430">📘 Mastering Custom Connectors in Power Apps &amp; Power Automate</h1>
<h2 data-start="432" data-end="446">📌 Overview</h2>
<p data-start="448" data-end="587">This training curriculum is designed to help learners understand, build, and implement <strong data-start="535" data-end="556">Custom Connectors</strong> in Microsoft Power Platform.</p>
<p data-start="589" data-end="735">The course progresses from API fundamentals to advanced enterprise governance and deployment scenarios, with hands-on exercises for every concept.</p>
<hr data-start="737" data-end="740">
<h1 data-start="742" data-end="766">🎯 Learning Objectives</h1>
<p data-start="768" data-end="820">By the end of this course, learners will be able to:</p>
<ul data-start="822" data-end="1186">
<li data-start="822" data-end="865">
<p data-start="824" data-end="865">Understand REST APIs and JSON structure</p>
</li>
<li data-start="866" data-end="907">
<p data-start="868" data-end="907">Create Custom Connectors from scratch</p>
</li>
<li data-start="908" data-end="964">
<p data-start="910" data-end="964">Configure authentication (API Key, Basic, OAuth 2.0)</p>
</li>
<li data-start="965" data-end="1014">
<p data-start="967" data-end="1014">Use Custom Connectors in Power Automate flows</p>
</li>
<li data-start="1015" data-end="1066">
<p data-start="1017" data-end="1066">Use Custom Connectors in Power Apps Canvas Apps</p>
</li>
<li data-start="1067" data-end="1110">
<p data-start="1069" data-end="1110">Implement error handling and versioning</p>
</li>
<li data-start="1111" data-end="1148">
<p data-start="1113" data-end="1148">Deploy connectors using solutions</p>
</li>
<li data-start="1149" data-end="1186">
<p data-start="1151" data-end="1186">Apply governance and DLP policies</p>
</li>
</ul>
<hr data-start="1188" data-end="1191">
<h1 data-start="1193" data-end="1248">📚 Module 1: API Foundations (Prerequisite Knowledge)</h1>
<h2 data-start="1250" data-end="1272">1.1 What is an API?</h2>
<h3 data-start="1274" data-end="1289">Description</h3>
<p data-start="1290" data-end="1445">An API (Application Programming Interface) allows two applications to communicate with each other. Power Platform uses APIs to connect to external systems.</p>
<h3 data-start="1447" data-end="1466">Reference Links</h3>
<ul data-start="1467" data-end="1591">
<li data-start="1467" data-end="1539">
<p data-start="1469" data-end="1539">Web API Overview<br data-start="1485" data-end="1488">
<a data-start="1490" data-end="1539" rel="noopener" target="_new" class="decorated-link" href="https://learn.microsoft.com/en-us/aspnet/web-api/">https://learn.microsoft.com/en-us/aspnet/web-api/<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-mxwopdm6.svg#304883" fill="currentColor"></use></svg></span></a></p>
</li>
<li data-start="1540" data-end="1591">
<p data-start="1542" data-end="1591">REST API Introduction<br data-start="1563" data-end="1566">
<a data-start="1568" data-end="1591" rel="noopener" target="_new" class="decorated-link" href="https://restfulapi.net/">https://restfulapi.net/<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-mxwopdm6.svg#304883" fill="currentColor"></use></svg></span></a></p>
</li>
</ul>
<h3 data-start="1593" data-end="1614">Hands-On Exercise</h3>
<p data-start="1615" data-end="1633">Open in browser:</p>
<pre class="overflow-visible! px-0!" data-start="1634" data-end="1686"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>https:</span><span><span class="hljs-comment">//jsonplaceholder.typicode.com/posts/1</span></span><span>
</span></span></code></div></div></pre>
<p data-start="1687" data-end="1726">Observe the JSON response and identify:</p>
<ul data-start="1727" data-end="1769">
<li data-start="1727" data-end="1737">
<p data-start="1729" data-end="1737">Endpoint</p>
</li>
<li data-start="1738" data-end="1751">
<p data-start="1740" data-end="1751">Data format</p>
</li>
<li data-start="1752" data-end="1769">
<p data-start="1754" data-end="1769">Key-value pairs</p>
</li>
</ul>
<hr data-start="1771" data-end="1774">
<h2 data-start="1776" data-end="1804">1.2 REST API Architecture</h2>
<h3 data-start="1806" data-end="1821">Description</h3>
<p data-start="1822" data-end="1885">REST APIs use HTTP methods and resources to perform operations.</p>
<h3 data-start="1887" data-end="1906">Reference Links</h3>
<ul data-start="1907" data-end="2059">
<li data-start="1907" data-end="1978">
<p data-start="1909" data-end="1978">REST Architecture Guide<br data-start="1932" data-end="1935">
<a data-start="1937" data-end="1978" rel="noopener" target="_new" class="decorated-link cursor-pointer">https://restfulapi.net/rest-architecture/<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-mxwopdm6.svg#304883" fill="currentColor"></use></svg></span></a></p>
</li>
<li data-start="1979" data-end="2059">
<p data-start="1981" data-end="2059">HTTP Status Codes<br data-start="1998" data-end="2001">
<a data-start="2003" data-end="2059" rel="noopener" target="_new" class="decorated-link" href="https://developer.mozilla.org/en-US/docs/Web/HTTP/Status">https://developer.mozilla.org/en-US/docs/Web/HTTP/Status<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-mxwopdm6.svg#304883" fill="currentColor"></use></svg></span></a></p>
</li>
</ul>
<h3 data-start="2061" data-end="2082">Hands-On Exercise</h3>
<p data-start="2083" data-end="2097">Using Postman:</p>
<ul data-start="2098" data-end="2195">
<li data-start="2098" data-end="2138">
<p data-start="2100" data-end="2138">Send GET request to retrieve all posts</p>
</li>
<li data-start="2139" data-end="2175">
<p data-start="2141" data-end="2175">Send GET request for a single post</p>
</li>
<li data-start="2176" data-end="2195">
<p data-start="2178" data-end="2195">Compare responses</p>
</li>
</ul>
<hr data-start="2197" data-end="2200">
<h2 data-start="2202" data-end="2221">1.3 HTTP Methods</h2>
<h3 data-start="2223" data-end="2238">Description</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Method | Purpose
-- | --
GET | Retrieve data
POST | Create data
PUT | Update data
DELETE | Delete data

</div></div>
<h3 data-start="2378" data-end="2397">Reference Links</h3>
<ul data-start="2398" data-end="2488">
<li data-start="2398" data-end="2488">
<p data-start="2400" data-end="2488">HTTP Methods Documentation<br data-start="2426" data-end="2429">
<a data-start="2431" data-end="2488" rel="noopener" target="_new" class="decorated-link" href="https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods">https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-mxwopdm6.svg#304883" fill="currentColor"></use></svg></span></a></p>
</li>
</ul>
<h3 data-start="2490" data-end="2511">Hands-On Exercise</h3>
<p data-start="2512" data-end="2586">Send a POST request with JSON body using Postman and observe the response.</p>
<hr data-start="2588" data-end="2591">
<h2 data-start="2593" data-end="2614">1.4 JSON Structure</h2>
<h3 data-start="2616" data-end="2631">Description</h3>
<p data-start="2632" data-end="2674">APIs send and receive data in JSON format.</p>
<h3 data-start="2676" data-end="2695">Reference Links</h3>
<ul data-start="2696" data-end="2799">
<li data-start="2696" data-end="2746">
<p data-start="2698" data-end="2746">JSON Guide<br data-start="2708" data-end="2711">
<a data-start="2713" data-end="2746" rel="noopener" target="_new" class="decorated-link" href="https://www.json.org/json-en.html">https://www.json.org/json-en.html<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-mxwopdm6.svg#304883" fill="currentColor"></use></svg></span></a></p>
</li>
<li data-start="2747" data-end="2799">
<p data-start="2749" data-end="2799">JSON Formatter Tool<br data-start="2768" data-end="2771">
<a data-start="2773" data-end="2799" rel="noopener" target="_new" class="decorated-link" href="https://jsonformatter.org/">https://jsonformatter.org/<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-mxwopdm6.svg#304883" fill="currentColor"></use></svg></span></a></p>
</li>
</ul>
<h3 data-start="2801" data-end="2822">Hands-On Exercise</h3>
<p data-start="2823" data-end="2854">Copy API response and identify:</p>
<ul data-start="2855" data-end="2893">
<li data-start="2855" data-end="2864">
<p data-start="2857" data-end="2864">Objects</p>
</li>
<li data-start="2865" data-end="2873">
<p data-start="2867" data-end="2873">Arrays</p>
</li>
<li data-start="2874" data-end="2893">
<p data-start="2876" data-end="2893">Nested properties</p>
</li>
</ul>
<hr data-start="2895" data-end="2898">
<h2 data-start="2900" data-end="2925">1.5 API Authentication</h2>
<h3 data-start="2927" data-end="2942">Description</h3>
<p data-start="2943" data-end="2986">APIs use authentication mechanisms such as:</p>
<ul data-start="2987" data-end="3031">
<li data-start="2987" data-end="2996">
<p data-start="2989" data-end="2996">API Key</p>
</li>
<li data-start="2997" data-end="3019">
<p data-start="2999" data-end="3019">Basic Authentication</p>
</li>
<li data-start="3020" data-end="3031">
<p data-start="3022" data-end="3031">OAuth 2.0</p>
</li>
</ul>
<h3 data-start="3033" data-end="3052">Reference Links</h3>
<ul data-start="3053" data-end="3226">
<li data-start="3053" data-end="3180">
<p data-start="3055" data-end="3180">API Security Best Practices<br data-start="3082" data-end="3085">
<a data-start="3087" data-end="3180" rel="noopener" target="_new" class="decorated-link cursor-pointer">https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design#authentication<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-mxwopdm6.svg#304883" fill="currentColor"></use></svg></span></a></p>
</li>
<li data-start="3181" data-end="3226">
<p data-start="3183" data-end="3226">OAuth 2.0 Overview<br data-start="3201" data-end="3204">
<a data-start="3206" data-end="3226" rel="noopener" target="_new" class="decorated-link" href="https://oauth.net/2/">https://oauth.net/2/<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-mxwopdm6.svg#304883" fill="currentColor"></use></svg></span></a></p>
</li>
</ul>
<h3 data-start="3228" data-end="3249">Hands-On Exercise</h3>
<p data-start="3250" data-end="3355">Register on:<br>
<a data-start="3263" data-end="3293" rel="noopener" target="_new" class="decorated-link" href="https://openweathermap.org/api">https://openweathermap.org/api<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-mxwopdm6.svg#304883" fill="currentColor"></use></svg></span></a><br data-start="3293" data-end="3296">
Generate an API key and test the API in browser or Postman.</p>
<hr data-start="3357" data-end="3360">
<h1 data-start="3362" data-end="3410">📚 Module 2: Introduction to Custom Connectors</h1>
<h2 data-start="3412" data-end="3446">2.1 What is a Custom Connector?</h2>
<h3 data-start="3448" data-end="3463">Description</h3>
<p data-start="3464" data-end="3581">A Custom Connector allows Power Platform to connect to any external REST API that does not have a built-in connector.</p>
<h3 data-start="3583" data-end="3602">Reference Links</h3>
<ul data-start="3603" data-end="3698">
<li data-start="3603" data-end="3698">
<p data-start="3605" data-end="3698">Custom Connector Overview<br data-start="3630" data-end="3633">
<a data-start="3635" data-end="3698" rel="noopener" target="_new" class="decorated-link" href="https://learn.microsoft.com/en-us/connectors/custom-connectors/">https://learn.microsoft.com/en-us/connectors/custom-connectors/<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-mxwopdm6.svg#304883" fill="currentColor"></use></svg></span></a></p>
</li>
</ul>
<h3 data-start="3700" data-end="3721">Hands-On Exercise</h3>
<p data-start="3722" data-end="3815">Navigate to Power Apps → Custom Connectors<br data-start="3764" data-end="3767">
Explore existing connectors and review settings.</p>
<hr data-start="3817" data-end="3820">
<h1 data-start="3822" data-end="3864">📚 Module 3: Creating a Custom Connector</h1>
<h2 data-start="3866" data-end="3907">3.1 Create Custom Connector from Blank</h2>
<h3 data-start="3909" data-end="3928">Reference Links</h3>
<ul data-start="3929" data-end="4034">
<li data-start="3929" data-end="4034">
<p data-start="3931" data-end="4034">Create from Blank Guide<br data-start="3954" data-end="3957">
<a data-start="3959" data-end="4034" rel="noopener" target="_new" class="decorated-link" href="https://learn.microsoft.com/en-us/connectors/custom-connectors/define-blank">https://learn.microsoft.com/en-us/connectors/custom-connectors/define-blank<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-mxwopdm6.svg#304883" fill="currentColor"></use></svg></span></a></p>
</li>
</ul>
<h3 data-start="4036" data-end="4057">Hands-On Exercise</h3>
<p data-start="4058" data-end="4077">Create a connector:</p>
<ul data-start="4078" data-end="4146">
<li data-start="4078" data-end="4104">
<p data-start="4080" data-end="4104">Name: WeatherConnector</p>
</li>
<li data-start="4105" data-end="4123">
<p data-start="4107" data-end="4123">Configure Host</p>
</li>
<li data-start="4124" data-end="4146">
<p data-start="4126" data-end="4146">Configure Base URL</p>
</li>
</ul>
<hr data-start="4148" data-end="4151">
<h2 data-start="4153" data-end="4189">3.2 Define Actions and Parameters</h2>
<h3 data-start="4191" data-end="4210">Reference Links</h3>
<ul data-start="4211" data-end="4430">
<li data-start="4211" data-end="4309">
<p data-start="4213" data-end="4309">Define Actions<br data-start="4227" data-end="4230">
<a data-start="4232" data-end="4309" rel="noopener" target="_new" class="decorated-link cursor-pointer">https://learn.microsoft.com/en-us/connectors/custom-connectors/define-actions<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-mxwopdm6.svg#304883" fill="currentColor"></use></svg></span></a></p>
</li>
<li data-start="4310" data-end="4430">
<p data-start="4312" data-end="4430">Define OpenAPI Definition<br data-start="4337" data-end="4340">
<a data-start="4342" data-end="4430" rel="noopener" target="_new" class="decorated-link" href="https://learn.microsoft.com/en-us/connectors/custom-connectors/define-openapi-definition">https://learn.microsoft.com/en-us/connectors/custom-connectors/define-openapi-definition<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-mxwopdm6.svg#304883" fill="currentColor"></use></svg></span></a></p>
</li>
</ul>
<h3 data-start="4432" data-end="4453">Hands-On Exercise</h3>
<p data-start="4454" data-end="4468">Create Action:</p>
<ul data-start="4469" data-end="4562">
<li data-start="4469" data-end="4489">
<p data-start="4471" data-end="4489">Name: GetWeather</p>
</li>
<li data-start="4490" data-end="4505">
<p data-start="4492" data-end="4505">Method: GET</p>
</li>
<li data-start="4506" data-end="4535">
<p data-start="4508" data-end="4535">Add Query Parameter: city</p>
</li>
<li data-start="4536" data-end="4562">
<p data-start="4538" data-end="4562">Import sample response</p>
</li>
</ul>
<p data-start="4564" data-end="4583">Test the connector.</p>
<hr data-start="4585" data-end="4588">
<h2 data-start="4590" data-end="4621">3.3 Testing Custom Connector</h2>
<h3 data-start="4623" data-end="4642">Reference Links</h3>
<ul data-start="4643" data-end="4755">
<li data-start="4643" data-end="4755">
<p data-start="4645" data-end="4755">Test Custom Connector<br data-start="4666" data-end="4669">
<a data-start="4671" data-end="4755" rel="noopener" target="_new" class="decorated-link cursor-pointer">https://learn.microsoft.com/en-us/connectors/custom-connectors/test-custom-connector<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-mxwopdm6.svg#304883" fill="currentColor"></use></svg></span></a></p>
</li>
</ul>
<h3 data-start="4757" data-end="4778">Hands-On Exercise</h3>
<p data-start="4779" data-end="4796">Use the Test tab:</p>
<ul data-start="4797" data-end="4858">
<li data-start="4797" data-end="4818">
<p data-start="4799" data-end="4818">Provide sample city</p>
</li>
<li data-start="4819" data-end="4836">
<p data-start="4821" data-end="4836">Execute request</p>
</li>
<li data-start="4837" data-end="4858">
<p data-start="4839" data-end="4858">Troubleshoot errors</p>
</li>
</ul>
<hr data-start="4860" data-end="4863">
<h1 data-start="4865" data-end="4920">📚 Module 4: Using Custom Connector in Power Automate</h1>
<p data-start="4922" data-end="4968">Using: <span class="hover:entity-accent entity-underline inline cursor-pointer align-baseline"><span class="whitespace-normal">Microsoft Power Automate</span></span></p>
<h2 data-start="4970" data-end="5011">4.1 Create Flow Using Custom Connector</h2>
<h3 data-start="5013" data-end="5032">Reference Links</h3>
<ul data-start="5033" data-end="5247">
<li data-start="5033" data-end="5128">
<p data-start="5035" data-end="5128">Create Cloud Flow<br data-start="5052" data-end="5055">
<a data-start="5057" data-end="5128" rel="noopener" target="_new" class="decorated-link" href="https://learn.microsoft.com/en-us/power-automate/get-started-logic-flow">https://learn.microsoft.com/en-us/power-automate/get-started-logic-flow<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-mxwopdm6.svg#304883" fill="currentColor"></use></svg></span></a></p>
</li>
<li data-start="5129" data-end="5247">
<p data-start="5131" data-end="5247">Use Custom Connector in Flow<br data-start="5159" data-end="5162">
<a data-start="5164" data-end="5247" rel="noopener" target="_new" class="decorated-link cursor-pointer">https://learn.microsoft.com/en-us/connectors/custom-connectors/use-custom-connector<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-mxwopdm6.svg#304883" fill="currentColor"></use></svg></span></a></p>
</li>
</ul>
<h3 data-start="5249" data-end="5270">Hands-On Exercise</h3>
<p data-start="5271" data-end="5291">Create Instant Flow:</p>
<ul data-start="5292" data-end="5374">
<li data-start="5292" data-end="5321">
<p data-start="5294" data-end="5321">Add Custom Connector action</p>
</li>
<li data-start="5322" data-end="5348">
<p data-start="5324" data-end="5348">Store data in SharePoint</p>
</li>
<li data-start="5349" data-end="5374">
<p data-start="5351" data-end="5374">Send email notification</p>
</li>
</ul>
<hr data-start="5376" data-end="5379">
<h2 data-start="5381" data-end="5410">4.2 Error Handling in Flow</h2>
<h3 data-start="5412" data-end="5431">Reference Links</h3>
<ul data-start="5432" data-end="5534">
<li data-start="5432" data-end="5534">
<p data-start="5434" data-end="5534">Error Handling in Power Automate<br data-start="5466" data-end="5469">
<a data-start="5471" data-end="5534" rel="noopener" target="_new" class="decorated-link cursor-pointer">https://learn.microsoft.com/en-us/power-automate/error-handling<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-mxwopdm6.svg#304883" fill="currentColor"></use></svg></span></a></p>
</li>
</ul>
<h3 data-start="5536" data-end="5557">Hands-On Exercise</h3>
<p data-start="5558" data-end="5562">Add:</p>
<ul data-start="5563" data-end="5625">
<li data-start="5563" data-end="5570">
<p data-start="5565" data-end="5570">Scope</p>
</li>
<li data-start="5571" data-end="5592">
<p data-start="5573" data-end="5592">Configure Run After</p>
</li>
<li data-start="5593" data-end="5625">
<p data-start="5595" data-end="5625">Condition for non-200 response</p>
</li>
</ul>
<hr data-start="5627" data-end="5630">
<h1 data-start="5632" data-end="5683">📚 Module 5: Using Custom Connector in Power Apps</h1>
<p data-start="5685" data-end="5731">Using: <span class="hover:entity-accent entity-underline inline cursor-pointer align-baseline"><span class="whitespace-normal">Microsoft Power Apps</span></span></p>
<h2 data-start="5733" data-end="5774">5.1 Add Custom Connector to Canvas App</h2>
<h3 data-start="5776" data-end="5795">Reference Links</h3>
<ul data-start="5796" data-end="5919">
<li data-start="5796" data-end="5919">
<p data-start="5798" data-end="5919">Use Custom Connector in Canvas App<br data-start="5832" data-end="5835">
<a data-start="5837" data-end="5919" rel="noopener" target="_new" class="decorated-link" href="https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/register-custom-api">https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/register-custom-api<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-mxwopdm6.svg#304883" fill="currentColor"></use></svg></span></a></p>
</li>
</ul>
<h3 data-start="5921" data-end="5942">Hands-On Exercise</h3>
<p data-start="5943" data-end="5961">Create Canvas App:</p>
<ul data-start="5962" data-end="6057">
<li data-start="5962" data-end="5984">
<p data-start="5964" data-end="5984">Add TextInput (City)</p>
</li>
<li data-start="5985" data-end="5997">
<p data-start="5987" data-end="5997">Add Button</p>
</li>
<li data-start="5998" data-end="6020">
<p data-start="6000" data-end="6020">Call API on OnSelect</p>
</li>
<li data-start="6021" data-end="6057">
<p data-start="6023" data-end="6057">Display result in Label or Gallery</p>
</li>
</ul>
<hr data-start="6059" data-end="6062">
<h1 data-start="6064" data-end="6103">📚 Module 6: Authentication Deep Dive</h1>
<h2 data-start="6105" data-end="6133">6.1 API Key Configuration</h2>
<p data-start="6135" data-end="6226">Reference:<br data-start="6145" data-end="6148">
<a data-start="6148" data-end="6226" rel="noopener" target="_new" class="decorated-link cursor-pointer">https://learn.microsoft.com/en-us/connectors/custom-connectors/define-security<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-mxwopdm6.svg#304883" fill="currentColor"></use></svg></span></a></p>
<p data-start="6228" data-end="6293">Hands-On:<br>
Configure API key in header instead of query parameter.</p>
<hr data-start="6295" data-end="6298">
<h2 data-start="6300" data-end="6327">6.2 Basic Authentication</h2>
<p data-start="6329" data-end="6441">Reference:<br data-start="6339" data-end="6342">
<a data-start="6342" data-end="6441" rel="noopener" target="_new" class="decorated-link cursor-pointer">https://learn.microsoft.com/en-us/connectors/custom-connectors/define-security#basic-authentication<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-mxwopdm6.svg#304883" fill="currentColor"></use></svg></span></a></p>
<p data-start="6443" data-end="6509">Hands-On:<br>
Configure username/password authentication in connector.</p>
<hr data-start="6511" data-end="6514">
<h2 data-start="6516" data-end="6546">6.3 OAuth 2.0 Configuration</h2>
<p data-start="6548" data-end="6645">Reference:<br data-start="6558" data-end="6561">
<a data-start="6561" data-end="6645" rel="noopener" target="_new" class="decorated-link cursor-pointer">https://learn.microsoft.com/en-us/connectors/custom-connectors/define-oauth-settings<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-mxwopdm6.svg#304883" fill="currentColor"></use></svg></span></a></p>
<p data-start="6647" data-end="6705">Hands-On:<br>
Review OAuth fields and understand redirect URL.</p><!--EndFragment-->
</body>
</html>