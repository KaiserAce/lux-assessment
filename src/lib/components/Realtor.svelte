<script lang="ts">
	import { fly } from 'svelte/transition';
	import { Facebook, Phone, Instagram, Linkedin } from '@lucide/svelte';
	import Yelp from '$lib/assets/icons/YelpIcon.svelte';
	import agentPortrait from '$lib/assets/agent.webp';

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
	const agent = {
		name: 'Marci Metzger',
		bio: 'Marci was a REALTOR, then licensed Broker, in Washington State. Now, she is enjoying the sunshine, and helping clients in Southern Nevada. Having helped buyers and sellers in many markets since 1995, she is a wealth of knowledge.',
		stats: [{ label: 'Years Exp.', value: '30+' }]
	};
</script>

<section use:intersect class="relative overflow-x-clip bg-background px-8 py-24 lg:px-12">
	<div class="mx-auto max-w-[1200px]">
		<div class="grid grid-cols-1 items-center gap-16 lg:grid-cols-12">
			<div class="relative lg:col-span-5 {visible ? '' : 'opacity-0'}">
				<div
					class="absolute -top-6 -left-6 -z-10 h-full w-full translate-x-2 translate-y-2 border border-gold/20"
				></div>

				<div class="relative aspect-[4/5] overflow-hidden rounded-sm shadow-2xl">
					<img
						src={agentPortrait}
						alt={agent.name}
						class="h-full w-full object-cover transition-transform duration-1000 hover:scale-105"
					/>
				</div>

				<div
					class="absolute -right-8 bottom-8 hidden bg-foreground p-8 text-background shadow-2xl md:block"
				>
					<div class="grid grid-cols-1 gap-6">
						{#each agent.stats as stat}
							<div>
								<p class="font-serif text-2xl text-gold">{stat.value}</p>
								<p class="font-sans text-[10px] tracking-widest text-muted-foreground uppercase">
									{stat.label}
								</p>
							</div>
						{/each}
					</div>
				</div>
			</div>

			<div
				class="lg:col-span-7 {visible ? 'animate-reveal' : 'opacity-0'}"
				style:animation-delay="200ms"
			>
				<div class="mb-8">
					<h2 class="mb-4 font-serif text-5xl text-foreground md:text-6xl">
						{agent.name}
					</h2>
					<div class="h-px w-20 bg-gold"></div>
				</div>

				<p class="mb-8 max-w-xl font-sans text-lg leading-relaxed text-muted-foreground">
					{agent.bio}
				</p>

				<div
					class="flex flex-col items-start gap-8 border-t border-border pt-10 sm:flex-row sm:items-center"
				>
					<div class="flex gap-6">
						<a href="tel:2069196886" class="text-foreground transition-colors hover:text-gold">
							<Phone size={20} strokeWidth={1.2} />
						</a>
						<a
							href="https://www.facebook.com/MarciHomes/"
							class="text-foreground transition-colors hover:text-gold"
						>
							<Facebook size={20} strokeWidth={1.2} />
						</a>
						<a
							href="https://www.instagram.com/marciandlauren_nvrealtors/"
							class="text-foreground transition-colors hover:text-gold"
						>
							<Instagram size={20} strokeWidth={1.2} />
						</a>
						<a
							href="https://www.linkedin.com/in/marci-metzger-30642496/"
							class="text-foreground transition-colors hover:text-gold"
						>
							<Linkedin size={20} strokeWidth={1.2} />
						</a>
						<a
							href="https://www.yelp.com/biz/xr3yQN_m2SgO0R_7S6p62w"
							class="text-foreground transition-colors hover:text-gold"
						>
							<Yelp size={20} strokeWidth={1.2} />
						</a>
					</div>
				</div>
			</div>
		</div>
	</div>
</section>
