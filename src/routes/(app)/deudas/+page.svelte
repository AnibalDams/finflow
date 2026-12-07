<script lang="ts">
	import { enhance } from '$app/forms';
	import Icon from '#lib/components/ui/Icon.svelte';
	import ProgressBar from '#lib/components/ui/ProgressBar.svelte';
	import ConfirmDialog from '#lib/components/ui/ConfirmDialog.svelte';
	import { buttonClass } from '#lib/components/ui/button-styles';
	import { cn } from '#lib/utils/cn';
	import { enhanceForm } from '#lib/utils/enhance';
	import { addMonths, daysUntil, formatDayMonth, formatMonthName } from '#lib/utils/dates';
	import { DEBT_KIND_LABELS, DEBT_FREQUENCY_PERIODS } from '#lib/utils/labels';
	import { formatMoney } from '#lib/utils/money';
	import type { Debt, DebtKind } from '#lib/types/domain';
	import type { PageProps } from './$types';

	let { data }: PageProps = $props();

	let payingId = $state<string | null>(null);

	const now = new Date();

	const KIND_STYLES: Record<DebtKind, { accent: string; tile: string }> = {
		credit_card: { accent: 'border-l-tertiary', tile: 'bg-tertiary/10 text-tertiary' },
		personal: { accent: 'border-l-primary', tile: 'bg-primary/10 text-primary' },
		family: { accent: 'border-l-secondary', tile: 'bg-secondary/10 text-secondary' },
		mortgage: { accent: 'border-l-secondary', tile: 'bg-secondary/10 text-secondary' },
		other: { accent: 'border-l-outline-variant', tile: 'bg-level-1 text-muted' }
	};

	const filters = $derived([
		{ value: 'todas', label: `Todas (${data.counts.todas})`, href: '/deudas' },
		{
			value: 'tarjetas',
			label: `Tarjetas (${data.counts.tarjetas})`,
			href: '/deudas?tipo=tarjetas'
		},
		{
			value: 'prestamos',
			label: `Préstamos (${data.counts.prestamos})`,
			href: '/deudas?tipo=prestamos'
		},
		{ value: 'familia', label: `Familia (${data.counts.familia})`, href: '/deudas?tipo=familia' }
	]);

	const payoffDate = $derived(
		data.projection.baseline.months > 0
			? formatMonthName(addMonths(now, data.projection.baseline.months), true)
			: null
	);

	const kpis = $derived([
		{
			label: 'Deuda total pendiente',
			value: formatMoney(data.totals.remaining, data.currency),
			meta: `${data.active.length} ${data.active.length === 1 ? 'compromiso activo' : 'compromisos activos'}`,
			icon: 'account_balance',
			tone: 'tertiary' as const
		},
		{
			label: 'Compromiso mensual',
			value: formatMoney(data.totals.monthly, data.currency),
			meta: `${data.active.length} ${data.active.length === 1 ? 'cuota activa' : 'cuotas activas'}`,
			icon: 'event_repeat',
			tone: 'secondary' as const
		},
		{
			label: 'Total amortizado',
			value: formatMoney(data.totals.paid, data.currency),
			meta: `${Math.round(data.totals.progress)}% de ${formatMoney(data.totals.historical, data.currency)}`,
			icon: 'savings',
			tone: 'primary' as const
		},
		{
			label: 'Proyección deuda cero',
			value: payoffDate ?? 'Sin deudas',
			meta:
				data.active.length > 0 && data.projection.interestSaved > 0
					? `Ahorro estimado ${formatMoney(data.projection.interestSaved, data.currency)}`
					: 'Registra una deuda para proyectar',
			icon: 'rocket_launch',
			tone: 'ink' as const
		}
	]);

	const KPI_TONES = {
		primary: 'bg-primary/10 text-primary',
		secondary: 'bg-secondary/10 text-secondary',
		tertiary: 'bg-tertiary/10 text-tertiary',
		ink: 'bg-level-1 text-ink'
	} as const;

	function statusOf(debt: Debt): { label: string; tone: string } {
		const days = daysUntil(debt.nextDueDate, now);

		if (days < 0) return { label: 'Vencida', tone: 'bg-tertiary/10 text-tertiary' };
		if (debt.installmentsLeft <= 1) {
			return { label: 'Finaliza pronto', tone: 'bg-primary/10 text-primary' };
		}
		if (days === 0) return { label: 'Vence hoy', tone: 'bg-tertiary/10 text-tertiary' };
		if (days <= debt.alertDaysBefore) {
			return { label: `En ${days} días`, tone: 'bg-tertiary/10 text-tertiary' };
		}
		return { label: 'Al día', tone: 'bg-secondary/10 text-secondary' };
	}

	let confirmOpen = $state(false);
	let pendingDebt = $state<Debt | null>(null);
	let paymentForm = $state<HTMLFormElement | null>(null);

	function requestPayment(event: MouseEvent, debt: Debt): void {
		pendingDebt = debt;
		paymentForm = (event.currentTarget as HTMLButtonElement).form;
		confirmOpen = true;
	}

	function performPayment(): void {
		const form = paymentForm;
		paymentForm = null;
		form?.requestSubmit();
	}
</script>

<div class="space-y-4 px-4 pt-4 lg:mx-auto lg:max-w-[1440px] lg:space-y-6 lg:px-8 lg:pt-8 lg:pb-10">
	<header class="hidden flex-wrap items-start justify-between gap-6 lg:flex">
		<div>
			<p
				class="flex items-center gap-2 text-label-sm font-semibold tracking-[0.16em] text-primary uppercase"
			>
				<span class="size-1.5 rounded-full bg-primary-container" aria-hidden="true"></span>
				Módulo patrimonial pasivo
			</p>
			<h1 class="mt-1 text-title-xl tracking-tight text-ink">Gestor de obligaciones y deudas</h1>
			<p class="mt-1 max-w-2xl text-body text-on-surface-variant">
				Monitoreo riguroso de amortizaciones, optimización de flujos y calendario de vencimientos
				proyectado.
			</p>
		</div>
		<a href="/deudas/nueva" class={buttonClass('primary', 'md', false, 'shrink-0')}>
			<Icon name="add" size={18} />
			Registrar nueva deuda / cuota
		</a>
	</header>

	<section class="rounded-panel hero-surface p-5 shadow-hero lg:hidden">
		<header class="flex items-center justify-between gap-2">
			<span class="flex items-center gap-1.5 text-label-sm font-semibold tracking-wide uppercase">
				<Icon name="account_balance" size={16} class="text-primary-fixed" />
				Estado de amortización
			</span>
			<span
				class="flex items-center gap-1.5 rounded-full bg-hero-overlay px-2.5 py-1 text-label-sm font-semibold text-primary-fixed"
			>
				<span class="size-1.5 rounded-full bg-primary-container" aria-hidden="true"></span>
				En curso
			</span>
		</header>

		<p class="mt-4 text-label-sm font-semibold tracking-wide text-hero-foreground/60 uppercase">
			Deuda total pendiente
		</p>
		<p class="mt-1 flex items-baseline gap-1.5 tnum">
			<span class="text-[2rem] leading-none font-bold"
				>{formatMoney(data.totals.remaining, data.currency)}</span
			>
			<span class="text-body-sm text-hero-foreground/60">{data.currency}</span>
		</p>

		<div class="mt-4 grid grid-cols-2 gap-2">
			<div class="rounded-card bg-hero-overlay p-3">
				<p class="text-label-sm text-hero-foreground/60">Compromiso mensual</p>
				<p class="mt-0.5 tnum text-title-sm font-bold">
					{formatMoney(data.totals.monthly, data.currency)}
				</p>
				<p class="text-label-sm text-hero-foreground/60">
					{data.active.length}
					{data.active.length === 1 ? 'cuota activa' : 'cuotas activas'}
				</p>
			</div>
			<div class="rounded-card bg-hero-overlay p-3">
				<p class="text-label-sm text-hero-foreground/60">Total amortizado</p>
				<p class="mt-0.5 tnum text-title-sm font-bold">
					{formatMoney(data.totals.paid, data.currency)}
				</p>
				<p class="text-label-sm text-hero-foreground/60">
					de {formatMoney(data.totals.historical, data.currency)} hist.
				</p>
			</div>
		</div>

		<div class="mt-4 flex items-center justify-between text-label-sm">
			<span class="text-hero-foreground/70">Progreso de liberación</span>
			<span class="font-semibold text-primary-fixed">
				{Math.round(data.totals.progress)}% pagado
			</span>
		</div>
		<div class="mt-1.5 h-2 overflow-hidden rounded-full bg-hero-overlay" aria-hidden="true">
			<div
				class="h-full rounded-full bg-primary-container"
				style="width:{Math.min(100, data.totals.progress)}%"
			></div>
		</div>
	</section>

	<section
		class="hidden lg:grid lg:grid-cols-2 lg:gap-4 xl:grid-cols-4"
		aria-label="Resumen de deudas"
	>
		{#each kpis as kpi (kpi.label)}
			<article
				class="rounded-card border border-hairline/70 bg-surface-container-lowest p-5 shadow-card"
			>
				<div class="flex items-center justify-between gap-2">
					<p class="text-label font-medium text-on-surface-variant">{kpi.label}</p>
					<span
						class="flex size-9 items-center justify-center rounded-control {KPI_TONES[kpi.tone]}"
					>
						<Icon name={kpi.icon} size={19} />
					</span>
				</div>
				<p class="mt-3 truncate tnum text-title-lg font-bold tracking-tight text-ink">
					{kpi.value}
				</p>
				<p class="mt-1 text-body-sm text-muted">{kpi.meta}</p>
				{#if kpi.label === 'Total amortizado'}
					<div class="mt-3 h-1.5 overflow-hidden rounded-full bg-level-1" aria-hidden="true">
						<div
							class="h-full rounded-full bg-primary"
							style="width:{Math.min(100, data.totals.progress)}%"
						></div>
					</div>
				{/if}
			</article>
		{/each}
	</section>

	<a href="/deudas/nueva" class={buttonClass('primary', 'lg', true, 'lg:hidden')}>
		<span
			class="flex size-6 items-center justify-center rounded-full border-2 border-hero-foreground/70"
		>
			<Icon name="add" size={16} />
		</span>
		Registrar deuda / cuota
	</a>

	{#if data.alerts.length > 0}
		<section class="rounded-card bg-secondary/6 p-3.5">
			<div class="flex items-start gap-3">
				<span
					class="flex size-10 shrink-0 items-center justify-center rounded-full bg-surface-container-lowest text-secondary"
				>
					<Icon name="event_upcoming" size={20} />
				</span>
				<div class="min-w-0 flex-1">
					<div class="flex items-start justify-between gap-2">
						<p class="text-title-sm text-ink">Próximos 30 días</p>
						<span
							class="rounded-full bg-secondary/10 px-2 py-0.5 text-label-sm font-semibold text-secondary"
						>
							{data.alerts.length}
							{data.alerts.length === 1 ? 'alerta' : 'alertas'}
						</span>
					</div>
					<p class="mt-0.5 text-body-sm text-on-surface-variant">
						Programa tus cuotas antes de la fecha límite para blindar tu historial y evitar cargos
						moratorios.
					</p>
				</div>
			</div>

			<div
				class="-mx-1 mt-3 no-scrollbar flex gap-2 overflow-x-auto px-1 pb-1 lg:mx-0 lg:flex-wrap lg:overflow-visible lg:px-0"
			>
				{#each data.alerts as alert (alert.debt.id)}
					<a
						href={`/deudas/${alert.debt.id}`}
						class={cn(
							'flex shrink-0 items-center gap-1.5 rounded-control border bg-surface-container-lowest px-2.5 py-1.5 text-label-sm font-semibold whitespace-nowrap',
							alert.overdue ? 'border-tertiary/40 text-tertiary' : 'border-outline-variant text-ink'
						)}
					>
						<Icon name={alert.overdue ? 'error' : 'schedule'} size={14} />
						{formatDayMonth(alert.dueDate)} • {formatMoney(alert.amount, data.currency)}
					</a>
				{/each}
			</div>
		</section>
	{/if}

	<section>
		<div class="flex items-end justify-between gap-2">
			<h2 class="text-title-md text-ink">Obligaciones activas</h2>
			<span class="text-label-sm text-muted">
				{data.active.length}
				{data.active.length === 1 ? 'compromiso' : 'compromisos'}
			</span>
		</div>

		<div
			class="-mx-4 mt-2 no-scrollbar flex gap-2 overflow-x-auto px-4 pb-1 lg:mx-0 lg:flex-wrap lg:overflow-visible lg:px-0"
		>
			{#each filters as filter (filter.value)}
				<a
					href={filter.href}
					aria-current={data.filter === filter.value ? 'page' : undefined}
					class="shrink-0 rounded-full px-3 py-1.5 text-label-sm font-semibold whitespace-nowrap transition"
					class:bg-inverse-surface={data.filter === filter.value}
					class:text-inverse-on-surface={data.filter === filter.value}
					class:bg-level-1={data.filter !== filter.value}
					class:text-on-surface-variant={data.filter !== filter.value}
				>
					{filter.label}
				</a>
			{/each}
		</div>

		<div class="mt-2 space-y-3 lg:grid lg:grid-cols-2 lg:gap-4 lg:space-y-0">
			{#each data.filtered as debt (debt.id)}
				{@const style = KIND_STYLES[debt.kind]}
				{@const status = statusOf(debt)}
				{@const urgent = data.urgentIds.includes(debt.id)}
				<article
					class="rounded-card border border-l-4 border-hairline/70 {style.accent} bg-surface-container-lowest p-3.5 shadow-card lg:p-5"
				>
					<div class="flex items-start gap-3">
						<span
							class="flex size-11 shrink-0 items-center justify-center rounded-control {style.tile}"
						>
							<Icon name={debt.icon} size={22} />
						</span>
						<div class="min-w-0 flex-1">
							<div class="flex items-start justify-between gap-2">
								<div class="min-w-0">
									<p class="truncate text-title-sm text-ink">{debt.name}</p>
									<p class="truncate text-body-sm text-muted">
										{debt.creditor ?? DEBT_KIND_LABELS[debt.kind]}
									</p>
								</div>
								<span
									class="shrink-0 rounded-full px-2 py-0.5 text-label-sm font-semibold {status.tone}"
								>
									{status.label}
								</span>
							</div>
						</div>
					</div>

					<div class="mt-3 grid grid-cols-2 gap-2">
						<div>
							<p class="text-label-sm text-muted">Saldo restante</p>
							<p class="tnum text-title-sm font-bold text-ink">
								{formatMoney(debt.remainingAmount, data.currency)}
							</p>
							<p class="text-label-sm text-muted">
								de {formatMoney(debt.principalAmount, data.currency)} orig.
							</p>
						</div>
						<div class="text-right">
							<p class="text-label-sm text-muted">
								Cuota / {DEBT_FREQUENCY_PERIODS[debt.paymentFrequency]}
							</p>
							<p class="tnum text-title-sm font-bold text-ink">
								{formatMoney(debt.installmentAmount, data.currency)}
							</p>
							<p class="text-label-sm text-muted">Vence: {formatDayMonth(debt.nextDueDate)}</p>
							{#if debt.paymentFrequency !== 'monthly'}
								<p class="text-label-sm text-muted">
									≈ {formatMoney(debt.monthlyEquivalent, data.currency)}/mes
								</p>
							{/if}
						</div>
					</div>

					<div class="mt-3">
						<div class="flex items-center justify-between text-label-sm">
							<span class="text-on-surface-variant">
								{debt.installmentsPaid} de {debt.totalInstallments} cuotas amortizadas
							</span>
							<span class="font-semibold text-ink">{Math.round(debt.progressPercent)}%</span>
						</div>
						<div class="mt-1">
							<ProgressBar
								value={debt.progressPercent}
								size="sm"
								tone={urgent ? 'tertiary' : 'secondary'}
							/>
						</div>
					</div>

					<div class="mt-3 flex items-stretch gap-2">
						<form
							method="POST"
							action="?/pay"
							class="flex-1"
							use:enhance={enhanceForm({
								success: 'Pago registrado',
								onStart: () => (payingId = debt.id),
								onFinish: () => (payingId = null)
							})}
						>
							<input type="hidden" name="debtId" value={debt.id} />
							<input type="hidden" name="amount" value={debt.installmentAmount.toFixed(2)} />
							<input type="hidden" name="accountId" value={debt.accountId ?? ''} />
							<button
								type="button"
								class={buttonClass(urgent ? 'primary' : 'tonal', 'md', true)}
								disabled={payingId === debt.id}
								onclick={(event) => requestPayment(event, debt)}
							>
								{#if payingId === debt.id}
									<Icon name="progress_activity" size={18} class="animate-spin" />
								{:else}
									<Icon name="payments" size={18} />
								{/if}
								Pagar cuota ({formatMoney(debt.installmentAmount, data.currency)})
							</button>
						</form>
						<a
							href={`/deudas/${debt.id}`}
							class="flex w-11 shrink-0 items-center justify-center rounded-control border border-outline-variant bg-surface-container-lowest text-secondary"
							aria-label={`Ver detalle de ${debt.name}`}
						>
							<Icon name="calendar_month" size={20} />
						</a>
					</div>
				</article>
			{:else}
				<div class="rounded-card border border-dashed border-outline-variant px-4 py-8 text-center">
					<p class="text-body text-on-surface-variant">
						{data.active.length === 0
							? 'No tienes deudas activas. ¡Buen momento para planificar!'
							: 'No hay deudas en este filtro.'}
					</p>
					{#if data.active.length === 0}
						<a href="/deudas/nueva" class="mt-3 inline-flex text-label font-semibold text-primary">
							Registrar mi primera deuda
						</a>
					{/if}
				</div>
			{/each}
		</div>
	</section>

	{#if data.active.length > 0}
		<section class="rounded-card bg-secondary/6 p-4">
			<div class="flex items-start justify-between gap-2">
				<div>
					<p class="text-title-sm text-ink">Proyección de cero deudas</p>
					<p class="text-label-sm text-secondary">
						{payoffDate ?? 'Sin proyección disponible'}
					</p>
				</div>
				<span
					class="flex size-9 items-center justify-center rounded-full bg-secondary/12 text-secondary"
				>
					<Icon name="trending_down" size={20} />
				</span>
			</div>

			<p class="mt-2 text-body text-on-surface-variant">
				Manteniendo el ritmo actual de pagos programados ({formatMoney(
					data.projection.monthlyCommitment,
					data.currency
				)}/mes), saldarás tus pasivos en
				{data.projection.baseline.months}
				{data.projection.baseline.months === 1 ? 'mes' : 'meses'}.
				{#if data.projection.interestSaved > 0}
					Adelantar pagos a la deuda con mayor tasa podría ahorrarte hasta
					{formatMoney(data.projection.interestSaved, data.currency)} en intereses.
				{/if}
			</p>

			<div class="mt-3 flex items-center gap-2 border-t border-secondary/15 pt-3">
				<Icon name="savings" size={18} class="text-primary" />
				<p class="text-label-sm text-on-surface-variant">
					Ahorro estimado en intereses:
					<span class="tnum font-semibold text-ink">
						{formatMoney(data.projection.interestSaved, data.currency)}
					</span>
				</p>
			</div>
		</section>
	{/if}
</div>

<ConfirmDialog
	bind:open={confirmOpen}
	title={pendingDebt
		? `¿Registrar el pago de ${formatMoney(pendingDebt.installmentAmount, data.currency)}?`
		: '¿Registrar el pago?'}
	message={pendingDebt
		? `${pendingDebt.name} · se creará el gasto asociado.`
		: 'Se creará el gasto asociado.'}
	icon="payments"
	tone="info"
	confirmLabel="Pagar cuota"
	onconfirm={performPayment}
/>
