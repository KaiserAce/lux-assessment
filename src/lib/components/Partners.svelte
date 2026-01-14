<script lang="ts">
	import { fade } from 'svelte/transition';

	// Import partner logos from your assets folder
	import logo1 from '$lib/assets/partners/1.webp';
	import logo2 from '$lib/assets/partners/2.webp';
	import logo3 from '$lib/assets/partners/3.webp';
	import logo4 from '$lib/assets/partners/4.webp';

	const partners = [
		{ name: 'Entity One', src: logo1 },
		{ name: 'Entity Two', src: logo2 },
		{ name: 'Entity Three', src: logo3 },
		{ name: 'Entity Four', src: logo4 }
	];
</script>

<section class="border-t border-charcoal/5 bg-white py-24">
	<div class="mx-auto max-w-[1400px] px-6">
		<div class="group flex flex-wrap items-center justify-center gap-16 md:gap-24 lg:gap-64">
			{#each partners as partner}
				<div class="relative flex items-center justify-center">
					<img
						src={partner.src}
						class="
							visible
							h-16 w-auto
							object-contain opacity-100 grayscale-0 transition-all duration-500 ease-in-out group-hover:opacity-30 group-hover:grayscale hover:scale-110 hover:!opacity-100
							hover:!grayscale-0 md:h-20 lg:h-24
						"
					/>
				</div>
			{/each}
		</div>
	</div>
</section>
