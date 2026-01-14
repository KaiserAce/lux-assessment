<script lang="ts">
	import { Button } from '$lib/components/ui/button/index.js';
	import * as Field from '$lib/components/ui/field/index.js';
	import * as Select from '$lib/components/ui/select/index.js';
	import { Search, RotateCcw } from '@lucide/svelte';
	import { fade, fly } from 'svelte/transition';

	// State Management
	let location = $state<string>('');
	let type = $state<string>('');
	let sort = $state<string>('Newest First');
	let beds = $state<string>('');
	let baths = $state<string>('');

	let minPrice = $state('');
	let maxPrice = $state('');

	// Reusable style for Select Content to ensure luxury look & visibility
	const selectContentClass =
		'z-50 min-w-[200px] rounded-none border border-charcoal/10 bg-white p-2 shadow-2xl font-sans text-[10px] tracking-widest uppercase';
	const selectItemClass =
		'relative flex w-full cursor-pointer select-none items-center py-3 px-4 outline-none hover:bg-gold/10 hover:text-gold transition-colors focus:bg-gold/10 focus:text-gold';

	function formatCurrency(value: string) {
		const digits = value.replace(/\D/g, '');
		if (!digits) return '';
		return new Intl.NumberFormat('en-US', {
			style: 'currency',
			currency: 'USD',
			maximumFractionDigits: 0
		}).format(parseInt(digits));
	}

	function handlePriceInput(e: Event, mode: 'min' | 'max') {
		const target = e.target as HTMLInputElement;
		const formatted = formatCurrency(target.value);
		if (mode === 'min') minPrice = formatted;
		else maxPrice = formatted;
	}

	function clearFilters() {
		location = '';
		type = '';
		sort = 'Newest First';
		beds = '';
		baths = '';
		minPrice = '';
		maxPrice = '';
	}
</script>

<section
	class="relative flex min-h-[50vh] w-full items-center justify-center overflow-hidden px-6 py-20"
>
	<div in:fade={{ duration: 1500 }} class="absolute inset-0 z-0">
		<img src="find-bg.jpg" alt="Nevada Landscape" class="h-full w-full object-cover" />
		<div class="absolute inset-0 bg-charcoal/40 backdrop-blur-[1px]"></div>
	</div>

	<div class="relative z-10 w-full max-w-[1400px]">
		<div in:fly={{ y: 20, duration: 1000, delay: 200 }} class="mb-12 text-center text-white">
			<h2 class="font-serif text-4xl tracking-tight md:text-7xl">Find your dream home</h2>
			<div class="mx-auto mt-6 h-[1px] w-20 bg-white/30"></div>
		</div>

		<div
			in:fly={{ y: 40, duration: 1000, delay: 400 }}
			class="bg-white/95 p-8 shadow-2xl backdrop-blur-md lg:p-12"
		>
			<form onsubmit={(e) => e.preventDefault()}>
				<div class="grid grid-cols-1 items-end gap-8 md:grid-cols-2 lg:grid-cols-5">
					<Field.Field>
						<Field.Label
							class="mb-2 font-sans text-[10px] tracking-widest text-charcoal/60 uppercase"
							>Location</Field.Label
						>
						<Select.Root type="single" bind:value={location}>
							<Select.Trigger
								class="h-auto rounded-none border-0 border-b border-charcoal/20 bg-transparent px-0 pb-2 font-serif text-lg italic focus:border-gold focus:ring-0"
							>
								<span>{location || 'Select Area'}</span>
							</Select.Trigger>
							<Select.Content class={selectContentClass}></Select.Content>
						</Select.Root>
					</Field.Field>

					<Field.Field>
						<Field.Label
							class="mb-2 font-sans text-[10px] tracking-widest text-charcoal/60 uppercase"
							>Property Type</Field.Label
						>
						<Select.Root type="single" bind:value={type}>
							<Select.Trigger
								class="h-auto rounded-none border-0 border-b border-charcoal/20 bg-transparent px-0 pb-2 font-serif text-lg italic focus:border-gold focus:ring-0"
							>
								<span>{type || 'Any Type'}</span>
							</Select.Trigger>
							<Select.Content class={selectContentClass}></Select.Content>
						</Select.Root>
					</Field.Field>

					<div class="grid grid-cols-2 gap-4">
						<Field.Field>
							<Field.Label
								class="mb-2 font-sans text-[10px] tracking-widest text-charcoal/60 uppercase"
								>Beds</Field.Label
							>
							<Select.Root type="single" bind:value={beds}>
								<Select.Trigger
									class="h-auto rounded-none border-0 border-b border-charcoal/20 bg-transparent px-0 pb-2 font-serif text-lg italic"
								>
									<span>{beds || 'Any'}</span>
								</Select.Trigger>
								<Select.Content class={selectContentClass}>
									<Select.Item value="Studio" class={selectItemClass}>Studio</Select.Item>
									<Select.Item value="1+" class={selectItemClass}>1+ Beds</Select.Item>
									<Select.Item value="2+" class={selectItemClass}>2+ Beds</Select.Item>
									<Select.Item value="3+" class={selectItemClass}>3+ Beds</Select.Item>
									<Select.Item value="4+" class={selectItemClass}>4+ Beds</Select.Item>
									<Select.Item value="5+" class={selectItemClass}>5+ Beds</Select.Item>
									<Select.Item value="6+" class={selectItemClass}>6+ Beds</Select.Item>
								</Select.Content>
							</Select.Root>
						</Field.Field>
						<Field.Field>
							<Field.Label
								class="mb-2 font-sans text-[10px] tracking-widest text-charcoal/60 uppercase"
								>Baths</Field.Label
							>
							<Select.Root type="single" bind:value={baths}>
								<Select.Trigger
									class="h-auto rounded-none border-0 border-b border-charcoal/20 bg-transparent px-0 pb-2 font-serif text-lg italic"
								>
									<span>{baths || 'Any'}</span>
								</Select.Trigger>
								<Select.Content class={selectContentClass}>
									<Select.Item value="1+" class={selectItemClass}>1+ Baths</Select.Item>
									<Select.Item value="2+" class={selectItemClass}>2+ Baths</Select.Item>
									<Select.Item value="3+" class={selectItemClass}>3+ Baths</Select.Item>
									<Select.Item value="4+" class={selectItemClass}>4+ Baths</Select.Item>
									<Select.Item value="5+" class={selectItemClass}>5+ Baths</Select.Item>
									<Select.Item value="6+" class={selectItemClass}>6+ Baths</Select.Item>
								</Select.Content>
							</Select.Root>
						</Field.Field>
					</div>

					<Field.Field>
						<Field.Label
							class="mb-2 font-sans text-[10px] tracking-widest text-charcoal/60 uppercase"
							>Price Range</Field.Label
						>
						<div class="flex items-center gap-2">
							<input
								value={minPrice}
								oninput={(e) => handlePriceInput(e, 'min')}
								placeholder="Min $"
								class="h-auto w-full rounded-none border-0 border-b border-charcoal/20 bg-transparent px-0 pb-2 font-serif text-lg italic focus:border-gold focus:outline-none"
							/>
							<span class="font-light text-charcoal/30">—</span>
							<input
								value={maxPrice}
								oninput={(e) => handlePriceInput(e, 'max')}
								placeholder="Max $"
								class="h-auto w-full rounded-none border-0 border-b border-charcoal/20 bg-transparent px-0 pb-2 font-serif text-lg italic focus:border-gold focus:outline-none"
							/>
						</div>
					</Field.Field>

					<div class="pt-4 lg:pt-0">
						<Button
							type="submit"
							class="flex w-full items-center justify-center gap-3 rounded-none bg-charcoal py-8 text-[11px] tracking-[0.3em] text-white uppercase transition-all duration-500 hover:bg-gold hover:shadow-lg"
						>
							<Search size={14} />
							Search Listings
						</Button>
					</div>
				</div>

				<div
					class="mt-10 flex flex-wrap items-center justify-between gap-4 border-t border-charcoal/5 pt-6"
				>
					<div class="flex items-center gap-8">
						<span class="font-sans text-[9px] tracking-[0.2em] text-charcoal/40 uppercase"
							>Sort results by:</span
						>
						<Select.Root type="single" bind:value={sort}>
							<Select.Trigger
								class="h-auto w-auto border-none bg-transparent p-0 font-sans text-[10px] tracking-[0.2em] text-charcoal uppercase shadow-none transition-colors hover:text-gold"
							>
								<span>{sort}</span>
							</Select.Trigger>
							<Select.Content class={selectContentClass}>
								<Select.Item value="Newest" class={selectItemClass}>Newest</Select.Item>
								<Select.Item value="Oldest" class={selectItemClass}>Oldest</Select.Item>
								<Select.Item value="Least Expensive to Most" class={selectItemClass}
									>Least Expensive to Most</Select.Item
								>
								<Select.Item value="Most expensive to Least" class={selectItemClass}
									>Most Expensive to Least</Select.Item
								>
								<Select.Item value="Bedrooms (Low to High)" class={selectItemClass}
									>Bedrooms (Low to High)</Select.Item
								>
								<Select.Item value="Bedrooms (High to Low)" class={selectItemClass}
									>Bedrooms (High to Low)</Select.Item
								>
								<Select.Item value="Bathrooms (Low to High)" class={selectItemClass}
									>Bathrooms (Low to High)</Select.Item
								>
								<Select.Item value="Bathrooms (High to Low)" class={selectItemClass}
									>Bathrooms (High to Low)</Select.Item
								>
							</Select.Content>
						</Select.Root>
					</div>

					<button
						type="button"
						onclick={clearFilters}
						class="flex items-center gap-2 font-sans text-[9px] tracking-[0.3em] text-charcoal/40 uppercase transition-colors hover:text-gold"
					>
						<RotateCcw size={12} />
						Reset Filters
					</button>
				</div>
			</form>
		</div>
	</div>
</section>
