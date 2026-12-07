<script lang="ts">
	import { navigating, page } from '$app/state';
	import NavProgress from '#lib/components/app/NavProgress.svelte';
	import type { LayoutProps } from './$types';

	let { children }: LayoutProps = $props();
</script>

<a
	href="#contenido"
	class="sr-only focus:not-sr-only focus:fixed focus:top-3 focus:left-3 focus:z-[100] focus:rounded-control focus:bg-primary focus:px-4 focus:py-2 focus:text-label focus:font-semibold focus:text-on-primary"
>
	Saltar al contenido
</a>

<NavProgress top="env(safe-area-inset-top)" topLg="0px" />

<main
	id="contenido"
	tabindex="-1"
	class="flex w-full flex-1 flex-col pb-safe lg:py-10"
	aria-busy={navigating.to !== null}
>
	{#key page.route.id}
		<div
			class="animate-page-in flex w-full flex-1 flex-col lg:mx-auto lg:w-full lg:max-w-4xl lg:flex-none lg:rounded-panel lg:border lg:border-hairline/70 lg:bg-surface-container-lowest"
		>
			{@render children()}
		</div>
	{/key}
</main>
