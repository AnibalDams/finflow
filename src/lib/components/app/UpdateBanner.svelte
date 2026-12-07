<script lang="ts">
	import Icon from '#lib/components/ui/Icon.svelte';
	import { swUpdate } from '#lib/stores/sw-update.svelte';

	let dismissed = $state(false);
</script>

{#if swUpdate.updateReady && !dismissed}
	<div
		class="pointer-events-none fixed inset-x-0 bottom-[calc(env(safe-area-inset-bottom)+72px)] z-100 mx-auto w-full max-w-[430px] px-4 lg:right-6 lg:bottom-6 lg:left-auto lg:mx-0 lg:w-full lg:max-w-sm lg:px-0"
	>
		<div
			class="animate-rise pointer-events-auto flex items-center gap-2.5 rounded-card bg-inverse-surface px-3.5 py-2.5 text-inverse-on-surface shadow-elevated"
			role="status"
		>
			<Icon name="system_update" size={18} />
			<p class="min-w-0 flex-1 text-label">Nueva versión disponible</p>

			<button
				type="button"
				class="flex shrink-0 items-center gap-1.5 rounded-full bg-primary px-3 py-1.5 text-label-sm font-semibold text-on-primary transition active:scale-95 disabled:opacity-60"
				disabled={swUpdate.activating}
				onclick={() => swUpdate.activate()}
			>
				{#if swUpdate.activating}
					<Icon name="progress_activity" size={15} class="animate-spin" />
					Actualizando
				{:else}
					<Icon name="refresh" size={15} />
					Actualizar
				{/if}
			</button>

			<button
				type="button"
				class="flex size-8 shrink-0 items-center justify-center rounded-full text-inverse-on-surface/70 transition hover:bg-white/10 hover:text-inverse-on-surface"
				aria-label="Descartar aviso"
				onclick={() => (dismissed = true)}
			>
				<Icon name="close" size={16} />
			</button>
		</div>
	</div>
{/if}
