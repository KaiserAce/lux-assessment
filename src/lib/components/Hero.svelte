<script lang="ts">
	let y = $state(0);
	let parallaxOffset = $derived(y * 0.4);
</script>

<svelte:window bind:scrollY={y} />

<section class="relative h-screen w-full overflow-hidden bg-charcoal">
	<div
		class="absolute inset-0 z-0 h-[100%]"
		style="transform: translate3d(0, {parallaxOffset}px, 0);"
	>
		<img src="hero-bg.jpg" alt="Marci Metzger" class="h-full w-full object-cover brightness-60" />
		<div class="absolute inset-0 bg-gradient-to-b from-black/70 via-transparent to-black/40"></div>
	</div>

	<div
		class="relative z-10 flex h-full w-full flex-col items-center justify-center px-4 text-center"
	>
		<div class="animate-fade-up">
			<p class="mb-4 font-sans text-[10px] font-medium tracking-[0.6em] text-gold uppercase">
				Pahrump Realtor
			</p>
		</div>

		<div class="animate-fade-up" style="animation-delay: 200ms;">
			<div
				class="mb-6 h-32 w-64 bg-white md:h-44 md:w-96"
				style="mask-image: url('logo.svg'); -webkit-mask-image: url('logo.svg'); mask-repeat: no-repeat; mask-size: contain; mask-position: center;"
			></div>
		</div>

		<div class="animate-fade-up" style="animation-delay: 400ms;">
			<h1
				class="font-serif text-3xl tracking-[0.1em] text-white uppercase drop-shadow-2xl md:text-5xl lg:text-6xl"
			>
				The Ridge <span class="block md:inline">Realty Group</span>
			</h1>
		</div>
	</div>

	<div class="absolute bottom-12 left-1/2 z-10 -translate-x-1/2">
		<div class="animate-breathe flex flex-col items-center gap-4">
			<span class="text-[9px] font-light tracking-[0.6em] text-white/80 uppercase">Explore</span>
			<div class="h-16 w-[1px] bg-gradient-to-b from-white via-white/40 to-transparent"></div>
		</div>
	</div>
</section>
