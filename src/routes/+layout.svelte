<script lang="ts">
	import '../app.css';
	import Navbar from '$lib/components/layout/navbar/index.svelte';
	// import Footer from '$lib/components/layout/footer.svelte';
	import MainContent from '$lib/components/layout/main-content.svelte';

	let { children } = $props();
</script>

<Navbar />

<MainContent>
	{@render children()}
</MainContent>

<!-- <Footer /> -->
