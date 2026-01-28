<script lang="ts">
	let { children } = $props();
</script>

<main class="min-h-screen pt-16 pb-20">
	<div class="mx-auto max-w-7xl px-4 py-12 sm:px-6 lg:px-8">
		{@render children?.()}
	</div>
</main>

<style>
</style>
