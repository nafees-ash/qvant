<script lang="ts">
	const currentYear = new Date().getFullYear();
</script>

<footer class="bg-secondary text-secondary-foreground mt-20">
	<div class="mx-auto max-w-7xl px-4 py-12 sm:px-6 lg:px-8">
		<div class="grid grid-cols-1 gap-8 md:grid-cols-3">
			<!-- Company Info -->
			<div>
				<h3 class="mb-4 text-lg font-bold">MyApp</h3>
				<p class="text-sm opacity-75">Build modern web applications with SvelteKit.</p>
			</div>

			<!-- Quick Links -->
			<div>
				<h4 class="mb-4 text-lg font-bold">Quick Links</h4>
				<ul class="space-y-2 text-sm">
					<li>
						<a href="/" class="opacity-75 transition-opacity hover:opacity-100">Home</a>
					</li>
					<li>
						<a href="/about" class="opacity-75 transition-opacity hover:opacity-100">About</a>
					</li>
					<li>
						<a href="/contact" class="opacity-75 transition-opacity hover:opacity-100">Contact</a>
					</li>
				</ul>
			</div>

			<!-- Legal -->
			<div>
				<h4 class="mb-4 text-lg font-bold">Legal</h4>
				<ul class="space-y-2 text-sm">
					<li>
						<a href="/privacy-policy" class="opacity-75 transition-opacity hover:opacity-100"
							>Privacy Policy</a
						>
					</li>
					<li>
						<a href="/terms-of-service" class="opacity-75 transition-opacity hover:opacity-100"
							>Terms of Service</a
						>
					</li>
					<li>
						<a href="/cookie-policy" class="opacity-75 transition-opacity hover:opacity-100"
							>Cookie Policy</a
						>
					</li>
				</ul>
			</div>
		</div>

		<!-- Divider -->
		<div class="border-border mt-8 border-t pt-8">
			<p class="text-center text-sm opacity-75">
				&copy; {currentYear} MyApp. All rights reserved.
			</p>
		</div>
	</div>
</footer>

<style>
</style>
