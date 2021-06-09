<div id="main"># Global

<section>

<header></header>

<article>### Members #### <span class="type-signature">(constant)</span> server<span class="type-signature"></span>

<div class="description">This listens to the port 3001</div>

<dl class="details">

<dt class="tag-source">Source:</dt>

<dd class="tag-source">* [start.js](start.js.html), [line 64](start.js.html#line64)</dd>

</dl>

### Methods #### <span class="type-signature"></span>appendBullet<span class="signature">(bulletId, inputValue, bulletType, signifier, completed, childId)</span><span class="type-signature"></span>

<div class="description">Appends a bullet into the bullet container</div>

##### Parameters:

<table class="params">

<thead>

<tr>

<th>Name</th>

<th>Type</th>

<th>Default</th>

<th class="last">Description</th>

</tr>

</thead>

<tbody>

<tr>

<td class="name">`bulletId`</td>

<td class="type"><span class="param-type">string</span></td>

<td class="default"></td>

<td class="description last">The bullet id of the parent, or of the bullet itself</td>

</tr>

<tr>

<td class="name">`inputValue`</td>

<td class="type"><span class="param-type">string</span></td>

<td class="default"></td>

<td class="description last">The content of the bullet being added</td>

</tr>

<tr>

<td class="name">`bulletType`</td>

<td class="type"><span class="param-type">string</span></td>

<td class="default"></td>

<td class="description last">The type of the bullet that shows up next to the bullet</td>

</tr>

<tr>

<td class="name">`signifier`</td>

<td class="type"><span class="param-type">string</span></td>

<td class="default"></td>

<td class="description last">The category of the bullet</td>

</tr>

<tr>

<td class="name">`completed`</td>

<td class="type"><span class="param-type">string</span></td>

<td class="default"></td>

<td class="description last">Whether or not a bullet has been completed</td>

</tr>

<tr>

<td class="name">`childId`</td>

<td class="type"><span class="param-type">string</span></td>

<td class="default">None</td>

<td class="description last">Optional, is the ID of the bullet if it has a parent</td>

</tr>

</tbody>

</table>

<dl class="details">

<dt class="tag-source">Source:</dt>

<dd class="tag-source">* [docs/assets/js/journal.js](docs_assets_js_journal.js.html), [line 150](docs_assets_js_journal.js.html#line150)</dd>

</dl>

#### <span class="type-signature"></span>createBullet<span class="signature">(inputValue, bulletType, signifier, parentId)</span><span class="type-signature"></span>

<div class="description">Create a bullet in the database</div>

##### Parameters:

<table class="params">

<thead>

<tr>

<th>Name</th>

<th>Type</th>

<th>Default</th>

<th class="last">Description</th>

</tr>

</thead>

<tbody>

<tr>

<td class="name">`inputValue`</td>

<td class="type"><span class="param-type">string</span></td>

<td class="default"></td>

<td class="description last">The content of the bullet to be created</td>

</tr>

<tr>

<td class="name">`bulletType`</td>

<td class="type"><span class="param-type">string</span></td>

<td class="default"></td>

<td class="description last">The bullet type displayed next to the li</td>

</tr>

<tr>

<td class="name">`signifier`</td>

<td class="type"><span class="param-type">string</span></td>

<td class="default"></td>

<td class="description last">The signifier denoting category</td>

</tr>

<tr>

<td class="name">`parentId`</td>

<td class="type"><span class="param-type">string</span></td>

<td class="default">None</td>

<td class="description last">The id of a parent bullet, optional</td>

</tr>

</tbody>

</table>

<dl class="details">

<dt class="tag-source">Source:</dt>

<dd class="tag-source">* [docs/assets/js/journal.js](docs_assets_js_journal.js.html), [line 244](docs_assets_js_journal.js.html#line244)</dd>

</dl>

#### <span class="type-signature"></span>editDaily<span class="signature">()</span><span class="type-signature"></span>

<div class="description">Hide and unhide the add bullet screen when clicked</div>

<dl class="details">

<dt class="tag-source">Source:</dt>

<dd class="tag-source">* [docs/assets/js/journal.js](docs_assets_js_journal.js.html), [line 316](docs_assets_js_journal.js.html#line316)</dd>

</dl>

#### <span class="type-signature">(async)</span> loadCurrentDay<span class="signature">()</span><span class="type-signature"></span>

<div class="description">Loads a daily/monthly from the URL params</div>

<dl class="details">

<dt class="tag-source">Source:</dt>

<dd class="tag-source">* [docs/assets/js/journal.js](docs_assets_js_journal.js.html), [line 66](docs_assets_js_journal.js.html#line66)</dd>

</dl>

#### <span class="type-signature">(async)</span> newBulletFromInputBox<span class="signature">()</span><span class="type-signature"></span>

<div class="description">Creates a new bullet when the "add" button is clicked</div>

<dl class="details">

<dt class="tag-source">Source:</dt>

<dd class="tag-source">* [docs/assets/js/journal.js](docs_assets_js_journal.js.html), [line 282](docs_assets_js_journal.js.html#line282)</dd>

</dl>

#### <span class="type-signature">(async)</span> newBulletFromParentBullet<span class="signature">()</span><span class="type-signature"></span>

<div class="description">Create a new bullet that has a parent when the "add" button is clicked</div>

<dl class="details">

<dt class="tag-source">Source:</dt>

<dd class="tag-source">* [docs/assets/js/journal.js](docs_assets_js_journal.js.html), [line 294](docs_assets_js_journal.js.html#line294)</dd>

</dl>

#### <span class="type-signature"></span>nextView<span class="signature">()</span><span class="type-signature"></span>

<div class="description">Switches the daily to the next day by setting the url parms</div>

<dl class="details">

<dt class="tag-source">Source:</dt>

<dd class="tag-source">* [docs/assets/js/daily.js](docs_assets_js_daily.js.html), [line 17](docs_assets_js_daily.js.html#line17)</dd>

</dl>

#### <span class="type-signature"></span>previousView<span class="signature">()</span><span class="type-signature"></span>

<div class="description">Switches the daily to the previous day by setting the url parms</div>

<dl class="details">

<dt class="tag-source">Source:</dt>

<dd class="tag-source">* [docs/assets/js/daily.js](docs_assets_js_daily.js.html), [line 28](docs_assets_js_daily.js.html#line28)</dd>

</dl>

#### <span class="type-signature"></span>updateFields<span class="signature">(res, req)</span><span class="type-signature"></span> ##### Parameters:

<table class="params">

<thead>

<tr>

<th>Name</th>

<th>Type</th>

<th class="last">Description</th>

</tr>

</thead>

<tbody>

<tr>

<td class="name">`res`</td>

<td class="type"><span class="param-type">res</span></td>

<td class="description last">The response by which to send back the results of the operation.</td>

</tr>

<tr>

<td class="name">`req`</td>

<td class="type"><span class="param-type">*</span></td>

<td class="description last">The request that contains the data to update the field. Valid update fields passed in the body are of the form: "updateField":{"key1": "value1", "key2": "value2"}</td>

</tr>

</tbody>

</table>

<dl class="details">

<dt class="tag-source">Source:</dt>

<dd class="tag-source">* [scripts/update_fields.js](scripts_update_fields.js.html), [line 15](scripts_update_fields.js.html#line15)</dd>

</dl>

</article>

</section>

</div>

<nav>## [Home](index.html) ### Global * [appendBullet](global.html#appendBullet) * [createBullet](global.html#createBullet) * [editDaily](global.html#editDaily) * [loadCurrentDay](global.html#loadCurrentDay) * [newBulletFromInputBox](global.html#newBulletFromInputBox) * [newBulletFromParentBullet](global.html#newBulletFromParentBullet) * [nextView](global.html#nextView) * [previousView](global.html#previousView) * [server](global.html#server) * [updateFields](global.html#updateFields)</nav>

<footer><<<<<<< HEAD Documentation generated by [JSDoc 3.6.4](https://github.com/jsdoc/jsdoc) on Fri May 28 2021 04:15:52 GMT+0000 (Coordinated Universal Time) ======= Documentation generated by [JSDoc 3.6.4](https://github.com/jsdoc/jsdoc) on Fri May 28 2021 09:39:36 GMT+0000 (Coordinated Universal Time) >>>>>>> 53e7c2899bd01b56b4c6602899e5107b24761a75</footer>

<script>prettyPrint();</script>