<script>
	import LoginForm from './login-form.svelte';

	const standardMapUrl =
		'https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3221.365313331079!2d-115.9863456234384!3d36.157677503893664!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x80c6f1d24467385d%3A0xc66519f07449c258!2s3190%20NV-160%20f%2C%20Pahrump%2C%20NV%2089048!5e0!3m2!1sen!2sus!4v1700000000000!5m2!1sen!2sus';
</script>

<section class="flex min-h-[70vh] w-full flex-col items-center justify-center bg-cream">
	<div class="flex w-full flex-col items-center px-4 py-12 text-center md:py-16">
		<span class="mb-3 font-sans text-[10px] font-medium tracking-[0.5em] text-gold uppercase">
			Inquiry
		</span>
		<h1 class="font-serif text-5xl leading-tight tracking-tight text-charcoal md:text-7xl">
			Call or Visit
		</h1>
		<div class="mt-4 h-[1px] w-12 bg-gold/40"></div>
	</div>

	<div class="w-full overflow-hidden border-y border-gold/10 bg-white shadow-2xl">
		<div class="flex flex-col lg:flex-row">
			<div class="flex-1 border-b border-gold/10 bg-white p-6 md:p-10 lg:border-r lg:border-b-0">
				<div class="w-full">
					<LoginForm />
				</div>
			</div>

			<div class="flex flex-1 flex-col justify-center bg-charcoal p-10 text-white">
				<div class="space-y-8">
					<div class="space-y-2">
						<h3 class="font-serif text-2xl tracking-wide uppercase">Marci Metzger</h3>
						<p class="font-sans text-[9px] tracking-[0.2em] text-gold uppercase">
							The Ridge Realty Group
						</p>
					</div>

					<div
						class="space-y-4 font-sans text-xs leading-relaxed font-light tracking-wider text-white/80"
					>
						<p class="max-w-[240px]">
							3190 HW-160, Suite F<br />
							Pahrump, Nevada 89048
						</p>

						<a
							href="tel:2069196886"
							class="flex items-center gap-3 text-gold transition-colors hover:text-white"
						>
							<span class="text-lg">✆</span>
							(206) 919-6886
						</a>
					</div>

					<div class="space-y-3 border-t border-white/10 pt-6">
						<p class="font-sans text-[10px] tracking-[0.3em] text-gold uppercase">Office Hours</p>
						<div class="space-y-1 font-sans text-[11px] tracking-widest text-white/60">
							<p>OPEN DAILY</p>
							<p class="text-white">8:00AM — 7:00PM</p>
						</div>
						<p class="pt-2 font-serif text-xs text-white/40 italic">
							Appointments available upon request.
						</p>
					</div>
				</div>
			</div>

			<div class="relative min-h-[450px] bg-charcoal lg:flex-[2]">
				<iframe
					title="The Ridge Realty Group Location"
					class="absolute inset-0 h-full w-full brightness-90 contrast-110 grayscale transition-all duration-1000 hover:brightness-100 hover:grayscale-0"
					frameborder="0"
					style="border:0;"
					src={standardMapUrl}
					allowfullscreen
					loading="lazy"
				></iframe>

				<div
					class="pointer-events-none absolute inset-0 bg-gradient-to-r from-black/20 via-transparent to-transparent"
				></div>

				<a
					href="https://www.google.com/maps/dir/?api=1&destination=3190+HW-160+Suite+F+Pahrump+NV+89048"
					target="_blank"
					class="absolute top-8 right-8 bg-gold px-6 py-3 font-sans text-[9px] tracking-[0.3em] text-white uppercase shadow-xl transition-all duration-500 hover:bg-charcoal"
				>
					Get Directions
				</a>
			</div>
		</div>
	</div>
</section>
