<script lang="ts">
	import * as Card from '$lib/components/ui/card/index.js';
	import { FieldGroup, Field, FieldSeparator } from '$lib/components/ui/field/index.js';
	import { Input } from '$lib/components/ui/input/index.js';
	import { Button } from '$lib/components/ui/button/index.js';
	import { Textarea } from '$lib/components/ui/textarea/index.js';
	import { cn } from '$lib/utils.js';
	import type { HTMLAttributes } from 'svelte/elements';
	import { Phone, MessageCircle } from '@lucide/svelte';

	let { class: className, ...restProps }: HTMLAttributes<HTMLDivElement> = $props();
</script>

<div class={cn('flex w-full flex-col gap-8', className)} {...restProps}>
	<Card.Root class="overflow-hidden border-none bg-transparent p-0 shadow-none">
		<Card.Content class="p-0">
			<form class="bg-white p-6 md:p-10 lg:p-12">
				<FieldGroup class="gap-8">
					<div class="mb-2 flex flex-col items-center gap-2 text-center">
						<h2 class="font-serif text-3xl tracking-tight text-charcoal md:text-4xl">
							Send a Message
						</h2>
						<div class="mt-2 h-[1px] w-12 bg-gold/40"></div>
					</div>

					<div class="space-y-10">
						<Field>
							<Input
								id="name"
								type="text"
								placeholder="Full Name"
								class="h-12 rounded-none border-0 border-b border-border bg-transparent px-0 text-lg italic transition-colors focus-visible:border-gold focus-visible:ring-0"
							/>
						</Field>

						<Field>
							<Input
								id="email"
								type="email"
								placeholder="Email Address*"
								required
								class="h-12 rounded-none border-0 border-b border-border bg-transparent px-0 text-lg italic transition-colors focus-visible:border-gold focus-visible:ring-0"
							/>
						</Field>

						<Field>
							<Textarea
								id="message"
								placeholder="Message"
								class="min-h-[120px] w-full resize-none rounded-none border-0 border-b border-border bg-transparent px-0 text-lg italic transition-colors focus-visible:border-gold focus-visible:ring-0"
							/>
						</Field>
					</div>

					<div class="grid grid-cols-1 gap-4 pt-6 md:grid-cols-2">
						<Field>
							<Button
								type="submit"
								class="w-full rounded-none bg-charcoal py-7 text-[11px] tracking-[0.2em] text-white uppercase transition-colors duration-500 hover:bg-gold"
							>
								Send Message
							</Button>
						</Field>

						<Field>
							<Button
								variant="outline"
								type="button"
								class="w-full gap-3 rounded-none border-charcoal/20 py-7 text-[11px] tracking-[0.2em] uppercase transition-all hover:bg-charcoal hover:text-white"
							>
								<MessageCircle size={16} />
								WhatsApp
							</Button>
						</Field>
					</div>
				</FieldGroup>
			</form>
		</Card.Content>
	</Card.Root>

	<p
		class="px-6 text-center font-sans text-[9px] leading-loose tracking-[0.2em] text-muted-foreground/60 uppercase"
	>
		This site is protected by reCAPTCHA and the
		<a href="#" class="text-charcoal underline underline-offset-4 hover:text-gold">Privacy Policy</a
		>
		apply.
	</p>
</div>
