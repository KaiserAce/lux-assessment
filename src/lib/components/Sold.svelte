<script lang="ts">
	import img1 from '$lib/assets/sold/1.webp';
	import img2 from '$lib/assets/sold/2.webp';
	import img3 from '$lib/assets/sold/3.webp';

	let visible = $state(false);

	function intersect(node: HTMLElement) {
		const observer = new IntersectionObserver(
			(entries) => {
				if (entries[0].isIntersecting) {
					setTimeout(() => {
						visible = true;
					}, 50);
				}
			},
			{
				threshold: 0.1,
				rootMargin: '0px 0px -50px 0px'
			}
		);
		observer.observe(node);
		return {
			destroy() {
				observer.disconnect();
			}
		};
	}

	const sections = [
		{
			img: img1,
			title: 'Top Residential Sales',
			desc: 'We helped nearly 90 clients in 2021, and closed 28.5 million in sales! Our team works hard everyday to grow and learn, so that we may continue to excel in our market. Our clients deserve our best, & we want to make sure our best is better every year.'
		},
		{
			img: img2,
			title: "Don't Just List it...",
			desc: 'Get it SOLD! We exhaust every avenue to ensure our listings are at the fingertips of every possible buyer, getting you top dollar for your home.'
		},
		{
			img: img3,
			title: 'Guide to Buyers',
			desc: 'Nobody knows the market like we do. Enjoy having a pro at your service. Market analysis, upgrades lists, contractors on speed dial, & more!'
		}
	];
</script>

<section use:intersect class="relative z-10 bg-background px-6 py-24 lg:py-32">
	<div class="mx-auto max-w-[1200px]">
		<div class="mb-24 text-center">
			<h2
				class="font-serif text-5xl text-foreground md:text-7xl
				{visible ? 'animate-reveal' : 'invisible'}"
			>
				Get it Sold
			</h2>
		</div>

		<div class="space-y-32">
			{#each sections as section, i}
				<div
					class="grid grid-cols-1 items-center gap-12 transition-opacity duration-500 lg:grid-cols-2
					{visible ? 'animate-reveal' : 'invisible'}"
					style:animation-delay="{i * 200}ms"
				>
					<div
						class="aspect-video overflow-hidden rounded-lg shadow-2xl {i % 2 === 1
							? 'lg:order-2'
							: ''}"
					>
						<img
							src={section.img}
							alt={section.title}
							class="h-full w-full object-cover transition-transform duration-[2000ms] hover:scale-105"
						/>
					</div>

					<div class="px-4 lg:px-12 {i % 2 === 1 ? 'lg:text-right' : 'lg:text-left'}">
						<div class="flex flex-col {i % 2 === 1 ? 'lg:items-end' : 'lg:items-start'}">
							<span class="mb-2 font-serif text-2xl text-gold italic">0{i + 1}</span>
							<h3 class="mb-6 font-serif text-3xl leading-tight text-foreground md:text-4xl">
								{section.title}
							</h3>
							<div class="mb-6 h-px w-12 bg-gold/50"></div>
							<p class="max-w-md font-sans text-lg leading-relaxed text-muted-foreground">
								{section.desc}
							</p>
						</div>
					</div>
				</div>
			{/each}
		</div>
	</div>
</section>
