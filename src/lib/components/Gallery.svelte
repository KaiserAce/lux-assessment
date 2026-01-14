<script lang="ts">
	import { fade, fly } from 'svelte/transition';
	import { X } from '@lucide/svelte';

	import img1 from '$lib/assets/gallery/1.webp';
	import img2 from '$lib/assets/gallery/2.webp';
	import img3 from '$lib/assets/gallery/3.webp';
	import img4 from '$lib/assets/gallery/4.webp';
	import img5 from '$lib/assets/gallery/5.webp';
	import img6 from '$lib/assets/gallery/6.webp';
	import img7 from '$lib/assets/gallery/7.webp';

	const images = [img1, img2, img3, img4, img5, img6, img7];
	const displayImages = [...images, ...images];

	let selectedImage = $state<(typeof images)[0] | null>(null);

	function openLightbox(img: (typeof images)[0]) {
		selectedImage = img;
		document.body.style.overflow = 'hidden';
	}

	function closeLightbox() {
		selectedImage = null;
		document.body.style.overflow = 'auto';
	}
</script>

<section class="overflow-hidden bg-cream py-8">
	<div class="mb-12 px-6 text-center">
		<h2
			in:fly={{ y: 20, duration: 1000 }}
			class="font-serif text-5xl tracking-tight text-charcoal md:text-7xl lg:text-8xl"
		>
			Gallery View
		</h2>
		<div class="mx-auto mt-6 h-[1px] w-24 bg-gold/30"></div>
	</div>

	<div class="group/carousel relative border-y border-gold/10 bg-white">
		<div
			class="animate-slow-scroll scrollbar-hide flex snap-x snap-mandatory overflow-x-auto scroll-smooth py-6 whitespace-nowrap"
		>
			{#each displayImages as item}
				<button
					onclick={() => openLightbox(item)}
					class="inline-block cursor-pointer snap-center border-none px-2 outline-none"
				>
					<div class="group relative aspect-[16/10] h-[45vh] overflow-hidden shadow-2xl">
						<img
							src={item}
							alt="Gallery Item"
							class="h-full w-full object-cover transition-transform duration-[2000ms] ease-out group-hover:scale-110"
						/>

						<div
							class="absolute inset-0 bg-gradient-to-t from-charcoal/80 via-transparent to-transparent opacity-0 transition-opacity duration-700 group-hover:opacity-100"
						></div>

						<div
							class="absolute bottom-6 left-6 translate-y-4 text-left opacity-0 transition-all duration-700 group-hover:translate-y-0 group-hover:opacity-100"
						>
							<p class="font-sans text-[10px] tracking-widest text-gold uppercase">
								Click to expand —
							</p>
						</div>
					</div>
				</button>
			{/each}
		</div>
	</div>

	{#if selectedImage}
		<div
			class="fixed inset-0 z-[100] flex items-center justify-center bg-charcoal/95 px-4 backdrop-blur-sm"
			transition:fade={{ duration: 300 }}
		>
			<button
				onclick={closeLightbox}
				class="absolute top-8 right-8 p-4 text-white transition-colors hover:text-gold"
			>
				<X size={40} strokeWidth={1} />
			</button>

			<div
				class="relative flex max-h-[90vh] w-full max-w-7xl flex-col items-center"
				in:fly={{ y: 20, duration: 500 }}
			>
				<img
					src={selectedImage}
					alt="Expanded view"
					class="h-full w-full border border-white/10 object-contain shadow-2xl"
				/>
			</div>

			<button class="absolute inset-0 -z-10 h-full w-full cursor-zoom-out" onclick={closeLightbox}
			></button>
		</div>
	{/if}
</section>
