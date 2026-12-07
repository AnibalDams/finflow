<script lang="ts">
	import { navigating, page } from '$app/state';
	import AppTopBar from '#lib/components/app/AppTopBar.svelte';
	import BottomNav from '#lib/components/app/BottomNav.svelte';
	import DesktopSidebar from '#lib/components/app/DesktopSidebar.svelte';
	import DesktopTopBar from '#lib/components/app/DesktopTopBar.svelte';
	import NavProgress from '#lib/components/app/NavProgress.svelte';
	import type { LayoutProps } from './$types';

	let { data, children }: LayoutProps = $props();

	const SECTIONS: Array<[string, string]> = [
		['/', 'Inicio'],
		['/movimientos', 'Movimientos'],
		['/metricas', 'Métricas'],
		['/planes', 'Planes'],
		['/deudas', 'Deudas'],
		['/cuentas', 'Cuentas'],
		['/ajustes', 'Ajustes']
	];

	const section = $derived(
		SECTIONS.find(([href]) =>
			href === '/' ? page.url.pathname === '/' : page.url.pathname.startsWith(href)
		)?.[1] ?? 'Inicio'
	);
</script>

<a
	href="#contenido"
	class="sr-only focus:not-sr-only focus:fixed focus:top-3 focus:left-3 focus:z-[100] focus:rounded-control focus:bg-primary focus:px-4 focus:py-2 focus:text-label focus:font-semibold focus:text-on-primary"
>
	Saltar al contenido
</a>

<NavProgress top="calc(env(safe-area-inset-top) + 64px)" topLg="0px" />

<AppTopBar {section} profile={data.profile} alerts={data.alerts} season={data.season?.id ?? null} />

<DesktopSidebar
	profile={data.profile}
	activeGoals={data.summaries.goals.active}
	activeDebts={data.summaries.debts.count}
	season={data.season?.id ?? null}
/>
<DesktopTopBar
	accounts={data.accounts}
	profile={data.profile}
	alerts={data.alerts}
	season={data.season?.id ?? null}
/>

<main
	id="contenido"
	tabindex="-1"
	class="flex w-full flex-1 flex-col pt-16 pb-28 lg:pt-[72px] lg:pb-0 lg:pl-[248px]"
	aria-busy={navigating.to !== null}
>
	{#key page.route.id}
		<div class="animate-page-in flex w-full min-w-0 flex-1 flex-col">
			{@render children()}
		</div>
	{/key}
</main>

<BottomNav season={data.season?.id ?? null} />
