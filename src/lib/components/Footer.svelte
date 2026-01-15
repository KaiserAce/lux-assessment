<script lang="ts">
	import { MapPin, Phone, Instagram, Facebook, Linkedin } from '@lucide/svelte';
	import YelpIcon from '$lib/assets/icons/YelpIcon.svelte';
	const currentYear = new Date().getFullYear();

	function scrollToTop() {
		window.scrollTo({ top: 0, behavior: 'smooth' });
	}
</script>

<footer class="border-t border-border bg-background pt-20 pb-12 text-foreground">
	<div class="mx-auto max-w-[1400px] px-6">
		<div class="flex flex-col flex-wrap justify-between gap-x-12 gap-y-16 lg:flex-row">
			<div class="flex flex-col space-y-8 lg:max-w-[400px]">
				<div class="h-16">
					<img
						src="logo.svg"
						alt="Marci Metzger Homes"
						class="h-full w-auto object-contain object-left"
					/>
				</div>
				<div class="flex gap-6">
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
						<YelpIcon size={20} strokeWidth={1.5} />
					</a>
				</div>
			</div>

			<div class="flex min-w-[180px] flex-col space-y-8">
				<h4 class="font-serif text-sm tracking-[0.3em] text-gold uppercase">Navigation</h4>
				<ul
					class="flex flex-col space-y-4 font-sans text-[11px] tracking-[0.2em] text-muted-foreground uppercase"
				>
					<li><a href="/" class="transition-colors hover:text-gold">Home</a></li>
					<li><a href="/" class="transition-colors hover:text-gold">Listings</a></li>
					<li><a href="/" class="transition-colors hover:text-gold">Let's Move</a></li>
					<li><a href="/" class="transition-colors hover:text-gold">About Us</a></li>
				</ul>
			</div>

			<div class="flex min-w-[240px] flex-col space-y-8">
				<h4 class="font-serif text-sm tracking-[0.3em] text-gold uppercase">Contact</h4>
				<ul
					class="flex flex-col space-y-5 font-sans text-[11px] tracking-[0.2em] text-muted-foreground uppercase"
				>
					<li class="flex items-center gap-4">
						<Phone size={14} class="text-gold" />
						<a href="tel:2069196886" class="transition-colors hover:text-gold">(206) 919-6886</a>
					</li>
					<li class="flex items-start gap-4">
						<MapPin size={14} class="mt-0.5 text-gold" />
						<span class="leading-relaxed normal-case">
							3190 HW-160, Suite F<br />
							Pahrump, NV 89048
						</span>
					</li>
				</ul>
			</div>
		</div>

		<div
			class="mt-20 flex flex-col items-center justify-between gap-10 border-t border-border pt-12 md:flex-row"
		>
			<div class="flex flex-col items-center gap-5 md:items-start">
				<p
					class="text-center font-sans text-[9px] tracking-[0.3em] text-muted-foreground uppercase md:text-left"
				>
					&copy; {currentYear} Marci METZGER Homes. All Rights Reserved.
				</p>
			</div>

			<button
				onclick={scrollToTop}
				class="group flex flex-row items-center gap-4 text-[9px] tracking-[0.4em] text-foreground uppercase transition-colors hover:text-gold"
			>
				<span>Back to Top</span>
				<div
					class="flex h-10 w-10 items-center justify-center rounded-full border border-border transition-all duration-500 group-hover:-translate-y-1 group-hover:border-gold"
				>
					<span class="text-lg">↑</span>
				</div>
			</button>
		</div>
	</div>
</footer>
