<script lang="ts">
	import logo1 from '$lib/assets/partners/1.webp';
	import logo2 from '$lib/assets/partners/2.webp';
	import logo3 from '$lib/assets/partners/3.webp';
	import logo4 from '$lib/assets/partners/4.webp';

	let visible = $state(false);

	function intersect(node: HTMLElement) {
		const observer = new IntersectionObserver(
			(entries) => {
				if (entries[0].isIntersecting) visible = true;
			},
			{ threshold: 0.1 }
		);
		observer.observe(node);
		return {
			destroy() {
				observer.disconnect();
			}
		};
	}

	const partners = [
		{ name: 'Entity One', src: logo1 },
		{ name: 'Entity Two', src: logo2 },
		{ name: 'Entity Three', src: logo3 },
		{ name: 'Entity Four', src: logo4 }
	];
</script>

<section use:intersect class="relative overflow-hidden bg-background py-20 lg:py-28">
	<div class="mx-auto max-w-[1400px] px-6">
		<div
			class="group flex flex-wrap items-center justify-center gap-12 md:gap-20 lg:gap-32 {visible
				? 'animate-reveal'
				: 'opacity-0'}"
		>
			{#each partners as partner}
				<div class="relative flex items-center justify-center">
					<img
						src={partner.src}
						alt="Partner Logo"
						class="
							h-10 w-auto object-contain
							opacity-40 grayscale transition-all duration-700 ease-in-out
							group-hover:opacity-20
							hover:scale-110 hover:!opacity-100 hover:!grayscale-0
							md:h-12 lg:h-14
						"
					/>
				</div>
			{/each}
		</div>
	</div>

	<div class="mx-auto mt-16 max-w-[1400px] px-6">
		<div class="h-px w-full bg-divider"></div>
	</div>
</section>
