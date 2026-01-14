<script lang="ts">
	import { MapPin, Mail, Phone, Instagram, Facebook, Linkedin } from '@lucide/svelte';
	const currentYear = new Date().getFullYear();

	function scrollToTop() {
		window.scrollTo({ top: 0, behavior: 'smooth' });
	}
</script>

<footer class="border-t border-border bg-white pt-12 pb-6 text-charcoal">
	<div class="mx-auto max-w-[1600px] px-4 lg:px-6">
		<div class="mb-16 grid grid-cols-1 gap-x-8 gap-y-12 md:grid-cols-2 lg:grid-cols-4">
			<div class="space-y-6">
				<div class="h-30 w-80">
					<img src="logo.svg" alt="Logo" class="h-full w-full object-contain object-left" />
				</div>
				<div class="flex gap-5">
					<a href="/" class="text-charcoal/40 transition-colors hover:text-gold"
						><Instagram size={18} /></a
					>
					<a href="/" class="text-charcoal/40 transition-colors hover:text-gold"
						><Facebook size={18} /></a
					>
					<a href="/" class="text-charcoal/40 transition-colors hover:text-gold"
						><Linkedin size={18} /></a
					>
				</div>
			</div>

			<div class="space-y-6">
				<h4 class="mb-4 font-serif text-lg font-medium tracking-widest text-charcoal uppercase">
					Contact
				</h4>
				<div class="space-y-5 text-sm font-light text-muted-foreground">
					<div class="flex items-center gap-3">
						<Phone size={16} class="shrink-0 text-gold" />
						<span>(123) 456-7890</span>
					</div>
					<div class="flex items-center gap-3">
						<Mail size={16} class="shrink-0 text-gold" />
						<span>concierge@estate.com</span>
					</div>
				</div>
			</div>
		</div>

		<div
			class="flex flex-col items-center justify-between gap-6 border-t border-border pt-6 md:flex-row"
		>
			<p class="text-[10px] tracking-[0.3em] text-muted-foreground uppercase">
				&copy; {currentYear} LUXURY ESTATE GROUP.
			</p>

			<button
				onclick={scrollToTop}
				class="group flex items-center gap-3 text-[10px] tracking-[0.3em] text-charcoal uppercase transition-colors hover:text-gold"
			>
				Scroll to top
				<div
					class="flex h-8 w-8 items-center justify-center rounded-full border border-border transition-colors group-hover:border-gold"
				>
					<span class="text-xs">↑</span>
				</div>
			</button>
		</div>
	</div>
</footer>
