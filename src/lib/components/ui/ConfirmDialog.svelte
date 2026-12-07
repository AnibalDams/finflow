<script lang="ts">
	import { tick } from 'svelte';
	import Icon from './Icon.svelte';
	import Sheet from './Sheet.svelte';
	import { buttonClass, type ButtonVariant } from './button-styles';

	type Tone = 'danger' | 'warning' | 'info';

	interface Props {
		open?: boolean;
		/** Pregunta que encabeza el diálogo, p. ej. «¿Eliminar este movimiento?». */
		title: string;
		/** Consecuencia de confirmar. */
		message: string;
		confirmLabel?: string;
		cancelLabel?: string;
		icon?: string;
		tone?: Tone;
		onconfirm: () => void;
		onclose?: () => void;
	}

	let {
		open = $bindable(false),
		title,
		message,
		confirmLabel = 'Confirmar',
		cancelLabel = 'Cancelar',
		icon = 'error',
		tone = 'danger',
		onconfirm,
		onclose
	}: Props = $props();

	const TONES: Record<Tone, string> = {
		danger: 'bg-tertiary/10 text-tertiary',
		warning: 'bg-warning/12 text-warning-ink',
		info: 'bg-secondary/10 text-secondary'
	};

	const CONFIRM_VARIANTS: Record<Tone, ButtonVariant> = {
		danger: 'danger',
		warning: 'danger',
		info: 'primary'
	};

	let cancelButton = $state<HTMLButtonElement | null>(null);

	// En acciones destructivas el foco arranca en «Cancelar», nunca en confirmar.
	$effect(() => {
		if (!open) return;
		void tick().then(() => cancelButton?.focus({ preventScroll: true }));
	});

	function cancel(): void {
		open = false;
		onclose?.();
	}

	function confirm(): void {
		open = false;
		onconfirm();
	}
</script>

<Sheet {title} bind:open {onclose}>
	{#snippet header({ close })}
		<div class="relative px-6 pt-8 pb-2 text-center">
			<button
				type="button"
				class="absolute top-4 right-4 flex size-9 items-center justify-center rounded-full text-on-surface-variant transition hover:bg-level-1"
				aria-label="Cerrar"
				onclick={close}
			>
				<Icon name="close" size={20} />
			</button>

			<span class="mx-auto flex size-16 items-center justify-center rounded-full {TONES[tone]}">
				<Icon name={icon} size={30} filled />
			</span>

			<h2 class="mt-6 text-title-md text-balance text-ink">{title}</h2>
			<p class="mx-auto mt-2 max-w-[32ch] text-body text-pretty text-muted">{message}</p>
		</div>
	{/snippet}

	{#snippet footer()}
		<div class="grid grid-cols-2 gap-3">
			<button
				type="button"
				class={buttonClass('outline', 'md', true)}
				bind:this={cancelButton}
				onclick={cancel}
			>
				{cancelLabel}
			</button>
			<button
				type="button"
				class={buttonClass(CONFIRM_VARIANTS[tone], 'md', true)}
				onclick={confirm}
			>
				{confirmLabel}
			</button>
		</div>
	{/snippet}
</Sheet>
