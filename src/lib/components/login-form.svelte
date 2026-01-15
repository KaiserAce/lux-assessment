<script lang="ts">
	import * as Card from '$lib/components/ui/card/index.js';
	import { cn } from '$lib/utils.js';
	import type { HTMLAttributes } from 'svelte/elements';
	import { MessageCircle } from '@lucide/svelte';

	let { class: className, ...restProps }: HTMLAttributes<HTMLDivElement> = $props();
</script>

<div class={cn('flex w-full flex-col gap-8', className)} {...restProps}>
	<Card.Root class="overflow-hidden border-none bg-transparent p-0 shadow-none">
		<Card.Content class="p-0">
			<form class="bg-background p-6 shadow-xl md:p-10 lg:p-12">
				<div class="flex flex-col gap-10">
					<div class="flex flex-col items-center gap-2 text-center">
						<h2 class="font-serif text-3xl tracking-tight text-foreground md:text-4xl">
							Send a Message
						</h2>
						<div class="mt-2 h-px w-12 bg-gold/40"></div>
					</div>

					<div class="space-y-8">
						<div class="group relative">
							<input
								id="name"
								type="text"
								placeholder="Full Name"
								class="h-12 w-full rounded-none border-0 border-b border-border bg-transparent px-0 text-lg text-foreground italic transition-colors placeholder:text-muted-foreground/40 focus:border-gold focus:outline-none"
							/>
						</div>

						<div class="group relative">
							<input
								id="email"
								type="email"
								placeholder="Email Address*"
								required
								class="h-12 w-full rounded-none border-0 border-b border-border bg-transparent px-0 text-lg text-foreground italic transition-colors placeholder:text-muted-foreground/40 focus:border-gold focus:outline-none"
							/>
						</div>

						<div class="group relative">
							<textarea
								id="message"
								placeholder="Message"
								class="min-h-[120px] w-full resize-none rounded-none border-0 border-b border-border bg-transparent px-0 pt-2 text-lg text-foreground italic transition-colors placeholder:text-muted-foreground/40 focus:border-gold focus:outline-none"
							></textarea>
						</div>
					</div>

					<div class="flex flex-col gap-4">
						<button
							type="submit"
							class="flex h-14 w-full items-center justify-center bg-foreground px-4 text-[11px] font-medium tracking-[0.2em] text-background uppercase transition-all duration-500 hover:bg-gold"
						>
							Send Message
						</button>

						<button
							type="button"
							class="flex h-14 w-full items-center justify-center gap-3 rounded-none border border-border px-4 text-[11px] font-medium tracking-[0.2em] text-foreground uppercase transition-all hover:bg-foreground hover:text-background"
						>
							<MessageCircle size={18} strokeWidth={1.2} />
							WhatsApp
						</button>
					</div>
				</div>
			</form>
		</Card.Content>
	</Card.Root>

	<p
		class="px-4 text-center font-sans text-[9px] leading-loose tracking-[0.2em] text-muted-foreground uppercase"
	>
		This site is protected by reCAPTCHA and the
		<a
			href="https://policies.google.com/privacy"
			class="text-foreground underline underline-offset-4 transition-colors hover:text-gold"
		>
			Google Privacy Policy
		</a>
		and
		<a
			href="https://policies.google.com/terms"
			class="text-foreground underline underline-offset-4 transition-colors hover:text-gold"
		>
			Terms of Service
		</a>
		applies.
	</p>
</div>
