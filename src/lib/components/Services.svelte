<script lang="ts">
	import img1 from '$lib/assets/services/1.webp';
	import img2 from '$lib/assets/services/2.webp';
	import img3 from '$lib/assets/services/3.webp';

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

	const services = [
		{
			img: img1,
			title: 'Real estate done right',
			desc: "Nervous about your property adventure? Don’t be. Whether you're getting ready to buy or sell your residence, looking at investment properties, or just curious about the markets, our team ensures you get the best experience possible!"
		},
		{
			img: img2,
			title: 'Commercial & Residential',
			desc: "Large or small, condo or mansion, we can find it and get at the price that's right. Fixer-uppers? Luxury? We can help with all of it! We live, work, and play in this community."
		},
		{
			img: img3,
			title: 'Rely on Expertise',
			desc: "Large or small, condo or mansion, we can find it and get at the price that's right. Fixer-uppers? Luxury? We can help with all of it! We live, work, and play in this community."
		}
	];
</script>

<section use:intersect class="bg-background px-6 py-24 lg:py-32">
	<div class="mx-auto max-w-[1400px]">
		<div class="mb-20 text-center {visible ? 'animate-reveal' : 'opacity-0'}">
			<h1 class="font-serif text-5xl tracking-tight text-foreground md:text-7xl">Our Services</h1>
			<div class="mx-auto mt-8 h-px w-24 bg-gold/30"></div>
		</div>

		<div class="grid grid-cols-1 gap-12 md:grid-cols-3 lg:gap-16">
			{#each services as service, i}
				<div
					class="group flex flex-col {visible ? 'animate-reveal' : 'opacity-0'}"
					style:animation-delay="{i * 150}ms"
				>
					<div class="relative mb-8 aspect-[3/4] overflow-hidden rounded-sm shadow-xl">
						<img
							src={service.img}
							alt={service.title}
							class="h-full w-full object-cover transition-transform duration-1000 group-hover:scale-105"
						/>

						<div
							class="pointer-events-none absolute inset-0 border-0 border-cream/20 transition-all duration-500 group-hover:border-[16px]"
						></div>
					</div>

					<div class="flex flex-grow flex-col">
						<div class="mb-4 flex items-center gap-3">
							<span class="font-serif text-xl text-gold italic">0{i + 1}</span>
							<div class="h-px w-8 bg-gold/40"></div>
						</div>

						<h2
							class="mb-4 font-serif text-3xl text-foreground transition-colors duration-300 group-hover:text-gold"
						>
							{service.title}
						</h2>

						<p class="font-sans text-base leading-relaxed text-muted-foreground">
							{service.desc}
						</p>
					</div>
				</div>
			{/each}
		</div>
	</div>
</section>
