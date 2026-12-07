<script lang="ts">
	import { resolve } from '$app/paths';
	import PixelSprite from '#lib/components/seasonal/PixelSprite.svelte';
	import SeasonalGarland from '#lib/components/seasonal/SeasonalGarland.svelte';
	import Icon from '#lib/components/ui/Icon.svelte';
	import Sheet from '#lib/components/ui/Sheet.svelte';
	import type { DashboardAlert, Profile } from '#lib/types/domain';
	import NotificationsSheet from './NotificationsSheet.svelte';

	interface Props {
		section: string;
		profile: Profile;
		alerts: DashboardAlert[];
		season?: string | null;
	}

	let { section, profile, alerts, season = null }: Props = $props();

	let notificationsOpen = $state(false);
	let menuOpen = $state(false);

	const initials = $derived(
		profile.fullName
			.split(/\s+/)
			.filter(Boolean)
			.slice(0, 2)
			.map((part) => part.charAt(0).toUpperCase())
			.join('') || 'FF'
	);
</script>

<header
	class="fixed inset-x-0 top-0 z-50 mx-auto w-full max-w-[430px] bg-surface/80 pt-safe shadow-[0_1px_8px_rgba(0,0,0,0.04)] backdrop-blur-xl lg:hidden"
>
	<div class="flex h-16 items-center justify-between px-4">
		<a
			href={resolve('/(app)')}
			class="flex items-center gap-2.5 rounded-control"
			aria-label="Ir al inicio de FinFlow"
		>
			<span class="relative inline-flex shrink-0">
				<span
					class="flex size-8 items-center justify-center rounded-control bg-primary text-on-primary"
				>
					<Icon name="account_balance_wallet" size={18} filled />
				</span>
				{#if season === 'navidad'}
					<PixelSprite
						name="hat"
						size={16}
						class="pointer-events-none absolute -top-2 -right-1.5 rotate-12"
					/>
				{/if}
			</span>
			<span class="flex flex-col">
				<span class="text-title-sm leading-none tracking-tight text-ink">FinFlow</span>
				<span class="text-label-sm font-medium text-on-surface-variant">{section}</span>
			</span>
		</a>

		<div class="flex items-center gap-0.5">
			<button
				type="button"
				class="relative flex size-11 items-center justify-center rounded-full text-on-surface-variant transition-colors hover:bg-level-1 hover:text-on-surface"
				aria-label={alerts.length > 0
					? `Notificaciones, ${alerts.length} avisos pendientes`
					: 'Notificaciones'}
				onclick={() => (notificationsOpen = true)}
			>
				<Icon name="notifications" size={22} />
				{#if alerts.length > 0}
					<span
						class="absolute top-2.5 right-2.5 size-2 rounded-full bg-tertiary ring-2 ring-surface"
					></span>
				{/if}
			</button>

			<button
				type="button"
				class="flex size-11 items-center justify-center rounded-full text-on-surface-variant transition-colors hover:bg-level-1 hover:text-on-surface"
				aria-label="Más secciones"
				aria-haspopup="dialog"
				onclick={() => (menuOpen = true)}
			>
				<Icon name="menu" size={22} />
			</button>

			<a
				href={resolve('/(app)/ajustes')}
				class="flex size-10 items-center justify-center rounded-full"
				aria-label="Abrir perfil y ajustes"
			>
				{#if profile.avatarUrl}
					<img
						src={profile.avatarUrl}
						alt=""
						class="size-8 rounded-full object-cover ring-2 ring-primary-container/20"
					/>
				{:else}
					<span
						class="flex size-8 items-center justify-center rounded-full bg-primary/12 text-label-sm font-bold text-primary ring-2 ring-primary-container/20"
					>
						{initials}
					</span>
				{/if}
			</a>
		</div>
	</div>

	{#if season === 'navidad'}
		<div class="relative h-3">
			<SeasonalGarland height={12} />
		</div>
	{/if}
</header>

<NotificationsSheet bind:open={notificationsOpen} {alerts} />

<Sheet title="Más" subtitle="Accesos rápidos" bind:open={menuOpen}>
	<nav class="space-y-1 pb-2" aria-label="Más secciones">
		<a
			href={resolve('/(app)/movimientos')}
			class="flex items-center gap-3 rounded-control px-3 py-3 transition hover:bg-level-1"
			onclick={() => (menuOpen = false)}
		>
			<span
				class="flex size-10 shrink-0 items-center justify-center rounded-control bg-primary/10 text-primary"
			>
				<Icon name="receipt_long" size={20} />
			</span>
			<span class="min-w-0 flex-1">
				<span class="block text-body font-medium text-ink">Movimientos</span>
				<span class="block text-body-sm text-muted">Historial, filtros y exportación</span>
			</span>
			<Icon name="chevron_right" size={18} class="shrink-0 text-muted-soft" />
		</a>

		<a
			href={resolve('/(app)/cuentas')}
			class="flex items-center gap-3 rounded-control px-3 py-3 transition hover:bg-level-1"
			onclick={() => (menuOpen = false)}
		>
			<span
				class="flex size-10 shrink-0 items-center justify-center rounded-control bg-secondary/10 text-secondary"
			>
				<Icon name="account_balance_wallet" size={20} />
			</span>
			<span class="min-w-0 flex-1">
				<span class="block text-body font-medium text-ink">Cuentas</span>
				<span class="block text-body-sm text-muted">Categorías y presupuestos</span>
			</span>
			<Icon name="chevron_right" size={18} class="shrink-0 text-muted-soft" />
		</a>
	</nav>
</Sheet>
