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

<section use:intersect class="overflow-hidden bg-background py-16 lg:py-24">
	<div class="mb-16 px-6 text-center {visible ? 'animate-reveal' : 'opacity-0'}">
		<h2 class="font-serif text-5xl tracking-tight text-foreground md:text-7xl lg:text-8xl">
			Gallery View
		</h2>
		<div class="mx-auto mt-8 h-px w-24 bg-gold/30"></div>
	</div>

	<div class="group/carousel relative border-y border-border bg-background">
		<div class="animate-slow-scroll scrollbar-hide flex py-8">
			{#each displayImages as item}
				<button
					onclick={() => openLightbox(item)}
					class="inline-block cursor-pointer border-none px-3 outline-none"
				>
					<div
						class="group relative aspect-[16/10] h-[40vh] overflow-hidden rounded-sm shadow-2xl md:h-[50vh]"
					>
						<img
							src={item}
							alt="Gallery Item"
							class="h-full w-full object-cover transition-transform duration-[2000ms] ease-out group-hover:scale-105"
						/>

						<div
							class="absolute inset-0 bg-gradient-to-t from-foreground/60 via-transparent to-transparent opacity-0 transition-opacity duration-700 group-hover:opacity-100"
						></div>

						<div
							class="absolute bottom-8 left-8 translate-y-4 text-left opacity-0 transition-all duration-700 group-hover:translate-y-0 group-hover:opacity-100"
						>
							<p class="font-sans text-[10px] tracking-[0.3em] text-gold-light uppercase">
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
			class="fixed inset-0 z-[100] flex items-center justify-center bg-foreground/95 px-6 backdrop-blur-md"
			transition:fade={{ duration: 400 }}
		>
			<button
				onclick={closeLightbox}
				class="absolute top-10 right-10 z-[110] p-4 text-background transition-colors hover:text-gold"
			>
				<X size={48} strokeWidth={1} />
			</button>

			<div
				class="relative flex max-h-[85vh] w-full max-w-7xl flex-col items-center"
				in:fly={{ y: 30, duration: 600 }}
			>
				<img
					src={selectedImage}
					alt="Expanded view"
					class="max-h-full max-w-full border border-gold/10 object-contain shadow-[0_0_50px_rgba(0,0,0,0.5)]"
				/>
			</div>

			<button
				class="absolute inset-0 -z-10 h-full w-full cursor-zoom-out"
				onclick={closeLightbox}
				aria-label="Close lightbox"
			></button>
		</div>
	{/if}
</section>
