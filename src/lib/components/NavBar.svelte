<script lang="ts">
	import { Phone } from '@lucide/svelte';

	let y = $state(0);
	let lastY = $state(0);
	let isVisible = $state(true);

	let isAtTop = $derived(y < 10);

	$effect(() => {
		if (y > lastY && y > 100) {
			isVisible = false;
		} else {
			isVisible = true;
		}
		lastY = y;
	});
</script>

<svelte:window bind:scrollY={y} />

<nav
	class="fixed top-0 right-0 left-0 z-50 border-b transition-all duration-700 ease-in-out
	{isVisible ? 'translate-y-0' : '-translate-y-full'} 
	{isAtTop
		? 'border-transparent bg-transparent py-8 text-white'
		: 'border-border bg-white/90 py-2 text-charcoal shadow-sm backdrop-blur-md'}"
>
	<div class="mx-auto max-w-[1600px] px-4 lg:px-6">
		<div class="flex h-16 items-center justify-between">
			<a href="/" class="group block h-10 w-32">
				<div
					class="h-full w-full bg-current transition-colors duration-500"
					style="mask-image: url('logo.svg'); -webkit-mask-image: url('logo.svg'); mask-repeat: no-repeat; mask-size: contain; mask-position: left;"
				></div>
			</a>

			<div class="hidden items-center gap-10 md:flex">
				{#each ['Home', 'Listings', "Let's Move", 'About Us'] as link}
					<a
						href="/"
						class="text-[11px] font-light tracking-[0.2em] uppercase transition-colors hover:text-gold"
					>
						{link}
					</a>
				{/each}
			</div>

			<div class="flex items-center">
				<a
					href="tel:2069196886"
					class="group flex items-center gap-3 text-[11px] tracking-[0.2em] uppercase"
				>
					<Phone size={16} class="text-gold" />
					<span class="hidden transition-colors group-hover:text-gold lg:inline"
						>(206) 919-6886</span
					>
				</a>
			</div>
		</div>
	</div>
</nav>
