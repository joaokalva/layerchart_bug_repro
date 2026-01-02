<script lang="ts">
	import "../app.css";
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<a href="/">Home</a>&nbsp;&nbsp;&nbsp;&nbsp;
<a href="/page_2">Another Page</a>
<br>
<br>
{@render children()}
