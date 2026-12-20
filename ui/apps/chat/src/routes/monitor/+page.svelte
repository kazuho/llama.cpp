<script lang="ts">
	import { Badge } from '@ggml-org/llama-ui/ui/badge';
	import { Empty, EmptyDescription, EmptyHeader, EmptyTitle } from '@ggml-org/llama-ui/ui/empty';
	import {
		Body as TableBody,
		Cell as TableCell,
		Head as TableHead,
		Header as TableHeader,
		Root as Table,
		Row as TableRow
	} from '@ggml-org/llama-ui/ui/table';
	import { Input } from '@ggml-org/llama-ui/ui/input';
	import {
		Content as SelectContent,
		Item as SelectItem,
		Root as Select,
		Trigger as SelectTrigger
	} from '@ggml-org/llama-ui/ui/select';
	import { APP_NAME } from '#lib/constants/index.ts';
	import { MONITOR_DROPS_ENABLED_LOCALSTORAGE_KEY } from '#lib/constants/storage.constants.ts';
	import { apiFetch } from '#lib/utils/index.ts';
	import { browser } from '$app/env';
	import { Switch } from '@ggml-org/llama-ui/ui/switch';
	import { onMount } from 'svelte';

	interface Aggregate {
		mean: number;
		median: number;
		p95: number;
		min: number;
		max: number;
		n: number;
	}

	interface MetricsRequest {
		id: string;
		time: number;
		duration_s: number;
		finish: string;
		prompt_tokens: number;
		cached_tokens: number;
		cache_key: string | null;
		conversation_id: string | null;
		output_tokens: number;
		prompt_ms: number;
		decode_ms: number;
		decode_tok_s: number;
		prefill_tok_s: number;
		error_message: string | null;
	}

	interface MetricsSnapshot {
		engine: { model: string; max_context: number };
		live: {
			state: string;
			busy: boolean;
			elapsed_s: number;
			prompt_tokens: number;
			prompt_processed: number;
			prompt_total: number;
			max_output_tokens: number | null;
			generated: number;
			tok_s: number;
			phase: string | null;
		};
		requests: MetricsRequest[];
		requests_kept: number;
		totals: {
			requests: number;
			prompt_tokens: number;
			cached_tokens: number;
			output_tokens: number;
		};
		stats: { decode_tok_s: Aggregate; prompt_tok_s: Aggregate; wall_s: Aggregate };
		finish_counts: Record<string, number>;
	}

	const POLL_MS = 2000;
	const REQUEST_LIMIT = 100;
	const LOG_LIMIT = 20;
	const NOTEWORTHY = ['error', 'disconnect', 'rejected'];

	let snapshot = $state<MetricsSnapshot | null>(null);
	let logFilter = $state('');
	let logQuery = $state('');
	let lastUpdated = $state('');
	let timer: ReturnType<typeof setInterval> | undefined;

	async function poll() {
		try {
			snapshot = await apiFetch<MetricsSnapshot>('/metrics?all_requests=true');
			lastUpdated = new Date().toLocaleTimeString();
		} catch {
			// keep the previous snapshot on poll failures
		}
	}

	onMount(() => {
		void poll();
		timer = setInterval(poll, POLL_MS);
		return () => clearInterval(timer);
	});

	const finishVariant = (finish: string) =>
		finish === 'error' || finish === 'rejected'
			? 'danger'
			: finish === 'disconnect'
				? 'warning'
				: finish === 'stop'
					? 'success'
					: 'secondary';

	const fmt = (n: number, digits = 1) =>
		Number.isFinite(n) ? n.toFixed(digits) : '—';
	const fmtCount = (n: number) => {
		if (!Number.isFinite(n)) return '—';
		if (n >= 1_000_000) return (n / 1_000_000).toFixed(1) + 'M';
		if (n >= 1_000) return (n / 1_000).toFixed(1) + 'K';
		return String(n);
	};
	const agg = (a: Aggregate | undefined, key: keyof Aggregate) =>
		a && a.n > 0 ? fmt(a[key] as number) : '—';
	const trunc = (s: string | null | undefined, n = 16) =>
		!s ? '—' : s.length > n ? s.slice(0, n) + '…' : s;
	const timeLabel = (epoch: number) =>
		epoch ? new Date(epoch * 1000).toLocaleTimeString() : '—';

	// requests are newest-first; the previous request with the same cache_key is the next one in the list.
	// A cached=0 with a warm same-key predecessor means the prompt prefix diverged; otherwise it is a new session/key.
	const coldCause = (r: MetricsRequest, requests: MetricsRequest[]): string => {
		if (r.cached_tokens > 0) return '';
		const prev = requests.find((p) => p.id !== r.id && p.cache_key === r.cache_key && p.cache_key !== null);
		if (prev && prev.cached_tokens > 0) return 'prefix diverged';
		if (r.cache_key === null) return 'no key';
		return 'key changed';
	};

	const logEntries = $derived.by(() => {
		if (!snapshot) return [];
		const q = logQuery.trim().toLowerCase();
		return snapshot.requests
			.filter((r) => NOTEWORTHY.includes(r.finish))
			.filter((r) => !logFilter || r.finish === logFilter)
			.filter(
				(r) =>
					!q ||
					(r.id || '').toLowerCase().includes(q) ||
					(r.error_message || '').toLowerCase().includes(q)
			)
			.slice(0, LOG_LIMIT);
	});

	const logCounts = $derived.by(() => {
		if (!snapshot) return '';
		const counts = snapshot.finish_counts;
		return NOTEWORTHY.map((k) => `${k} ${counts[k] || 0}`).join('  ·  ');
	});

	const progress = $derived.by(() => {
		if (!snapshot) return null;
		const live = snapshot.live;
		const isReading = live.state === 'reading';
		const isGenerating = live.state === 'generating';
		const readPct = isReading && live.prompt_total > 0
			? Math.round((live.prompt_processed / live.prompt_total) * 100)
			: isGenerating ? 100 : 0;
		const genPct = isGenerating && live.max_output_tokens
			? Math.round((live.generated / live.max_output_tokens) * 100)
			: 0;
		return { isReading, isGenerating, readPct, genPct, live };
	});

	// Citron (variant B): stretched fruit, on-curve bbox 6-122 x 22-88 (~1.6:1).
	// Juice, outline and clip all share CITRON_PATH.
	const CITRON_PATH =
		'M 6 54 C 3.5 46 10.9 38 20.8 35 C 25.7 27 38.1 22 50.4 22 C 56.6 17 71.4 17 77.5 22 C 89.9 20 102.2 25 109.7 32 C 120.7 37 125.7 47 122 55 C 126.9 62 119.5 72 110.9 77 C 103.5 84 91.1 89 77.5 88 C 68.9 94 52.9 92 45.5 86 C 33.1 86 19.6 79 17.1 71 C 7.2 67 4.8 60 6 54 Z';
	const LEAF_PATH = 'M 62 20 C 56 9 44 4 33 6 C 37 16 49 21 62 20 Z';
	const CITRON_YELLOW = 'oklch(0.82 0.17 95)';
	const JUICE_H = 77; // fruit y 17-94
	const DROP_DELAYS = [0, 0.45, 0.9, 1.3, 1.7];

	// Lerp the displayed drop duration toward the target so poll jumps stay smooth.
	let dropDur = $state(1.5);
	let dropTargetDur = 1.5;
	let dropsEnabled = $state(readDropsEnabled());

	function readDropsEnabled(): boolean {
		if (!browser) return true;
		return localStorage.getItem(MONITOR_DROPS_ENABLED_LOCALSTORAGE_KEY) !== 'false';
	}

	function setDropsEnabled(enabled: boolean) {
		dropsEnabled = enabled;
		if (browser) {
			localStorage.setItem(MONITOR_DROPS_ENABLED_LOCALSTORAGE_KEY, enabled ? 'true' : 'false');
		}
	}

	$effect(() => {
		// Drop speed follows the phase mean (stable), not the live tok/s (jumps).
		const stats = snapshot?.stats;
		const mean = progress?.isReading
			? stats?.prompt_tok_s?.mean ?? 0
			: progress?.isGenerating
				? stats?.decode_tok_s?.mean ?? 0
				: 0;
		dropTargetDur = mean > 0 ? Math.min(2.5, Math.max(1.0, 300 / mean)) : 1.5;
	});

	$effect(() => {
		let raf = requestAnimationFrame(function tick() {
			dropDur += (dropTargetDur - dropDur) * 0.2;
			raf = requestAnimationFrame(tick);
		});
		return () => cancelAnimationFrame(raf);
	});

	const juicePct = $derived(
		progress?.isReading ? progress.readPct : progress?.isGenerating ? progress.genPct : 0
	);
	const juiceY = $derived(JUICE_H * (1 - juicePct / 100));
	const leafFill = $derived(
		progress?.isReading
			? 'var(--fill-info)'
			: progress?.isGenerating
				? 'var(--fill-success)'
				: 'var(--fg-muted)'
	);
	const dropState = $derived(
		!dropsEnabled || !progress?.isReading && !progress?.isGenerating ? 'paused' : 'running'
	);
	const citronLabel = $derived.by(() => {
		if (!progress) return 'idle';
		const label = progress.isReading ? 'prefill' : progress.isGenerating ? 'decode' : 'idle';
		return `${label} ${juicePct} %, ${fmt(progress.live.tok_s, 1)} tok/s`;
	});

</script>

<svelte:head>
	<title>Monitor - {APP_NAME}</title>
</svelte:head>

<div class="mx-auto flex h-dvh w-full max-w-7xl flex-col gap-6 px-4 pt-(--page-top) md:px-8 md:pt-6">
	<div class="flex items-start gap-4">
		<div class="flex min-w-0 flex-col gap-1">
			<h1 class="text-heading tracking-tight">Monitor</h1>
			<p class="text-body-sm text-muted-foreground">
				Live engine state and recent requests, polled every {POLL_MS / 1000} seconds.
			</p>
		</div>
		{#if snapshot}
			<Badge variant={snapshot.live.busy ? 'warning' : 'success'} class="ml-auto">
				{snapshot.live.state}
			</Badge>
		{/if}
	</div>

	{#if snapshot}
		<div class="grid grid-cols-2 gap-4 sm:grid-cols-3 lg:grid-cols-7">
			<div class="card-surface rounded-xl p-4">
				<div class="text-caption text-muted-foreground">Model</div>
				<div class="text-body-sm font-semibold truncate" title={snapshot.engine.model}>
					{snapshot.engine.model}
				</div>
			</div>
			<div class="card-surface rounded-xl p-4">
				<div class="text-caption text-muted-foreground">Requests kept</div>
				<div class="text-body-sm font-semibold tabular-nums">{snapshot.requests_kept}</div>
			</div>
			<div class="card-surface rounded-xl p-4">
				<div class="text-caption text-muted-foreground">Wall time</div>
				<div class="text-body-sm font-semibold tabular-nums">
					mean {agg(snapshot.stats.wall_s, 'mean')} s · last {fmt(snapshot.requests[0]?.duration_s ?? 0, 2)} s
				</div>
			</div>
			<div class="card-surface rounded-xl p-4">
				<div class="text-caption text-muted-foreground">Cold cache</div>
				<div class="text-body-sm font-semibold tabular-nums">
					{snapshot.requests.filter((r) => r.cached_tokens === 0).length}
				</div>
			</div>
			<div class="card-surface rounded-xl p-4">
				<div class="text-caption text-muted-foreground">Decode mean</div>
				<div class="text-body-sm font-semibold tabular-nums">
					{agg(snapshot.stats.decode_tok_s, 'mean')} tok/s
				</div>
			</div>
			<div class="card-surface rounded-xl p-4">
				<div class="text-caption text-muted-foreground">Decode p95</div>
				<div class="text-body-sm font-semibold tabular-nums">
					{agg(snapshot.stats.decode_tok_s, 'p95')} tok/s
				</div>
			</div>
			<div class="card-surface rounded-xl p-4">
				<div class="text-caption text-muted-foreground">Prompt tok/s</div>
				<div class="text-body-sm font-semibold tabular-nums">
					mean {agg(snapshot.stats.prompt_tok_s, 'mean')} · last {fmt(snapshot.requests[0]?.prefill_tok_s ?? 0, 1)}
				</div>
			</div>
		</div>

		{#if progress}
			<div class="grid grid-cols-1 gap-4 lg:grid-cols-2">
				<!-- Work in progress: citron (variante B) -->
				<div class="card-surface rounded-xl p-4 flex flex-col gap-3">
					<div class="flex items-center justify-between">
						<h2 class="text-label font-semibold">Work in progress</h2>
						<label class="flex items-center gap-2 text-caption text-muted-foreground">
							<Switch
								checked={dropsEnabled}
								onCheckedChange={(checked) => setDropsEnabled(checked)}
								aria-label="Juice drops"
							/>
							Juice drops
						</label>
					</div>
					<div class="flex gap-4 items-center">
						<div class="flex flex-col items-center gap-1 shrink-0">
							<svg viewBox="0 0 133 126" width="130" height="123" fill="none" role="img" aria-label={citronLabel}>
								<defs>
									<clipPath id="citron-juice-clip">
										<path d={CITRON_PATH} />
									</clipPath>
								</defs>
								<!-- static clip: the juice rect translates inside it, it never spills out -->
								<g clip-path="url(#citron-juice-clip)">
									<rect
										x="0"
										y="17"
										width="133"
										height={JUICE_H}
										fill={CITRON_YELLOW}
										style="transform: translateY({juiceY}px);"
										class="citron-juice"
									/>
								</g>
								<path d={CITRON_PATH} stroke="currentColor" stroke-opacity="0.25" stroke-width="2" />
								<path d={LEAF_PATH} fill={leafFill} class="citron-leaf" />
								<g
									class="citron-drops"
									class:hidden={!dropsEnabled || (!progress?.isReading && !progress?.isGenerating)}
									style="--drop-dur: {dropDur}s; --drop-state: {dropState};"
								>
									{#each DROP_DELAYS as delay, i (i)}
										<circle
											class="citron-drop"
											cx={[25, 48, 70, 92, 110][i]}
											cy="98"
											r={i % 2 ? 2.5 : 3}
											fill={CITRON_YELLOW}
											style="animation-delay: {delay}s;"
										/>
									{/each}
								</g>
							</svg>
							<div class="text-body font-semibold tabular-nums min-w-[7ch] text-center">
								{fmt(progress.live.tok_s, 1)}
								<span class="text-caption text-muted-foreground font-normal"> tok/s</span>
							</div>
						</div>
						<div class="flex flex-col gap-2 min-w-0 flex-1 text-right">
							<div class="flex items-center gap-2 justify-end">
								<span
									class="size-2 rounded-full transition-colors duration-400 motion-reduce:transition-none"
									style="background: {progress.isReading ? 'var(--fill-info)' : 'var(--fg-muted)'};"
								></span>
								<span
									class="size-2 rounded-full transition-colors duration-400 motion-reduce:transition-none"
									style="background: {progress.isGenerating ? 'var(--fill-success)' : 'var(--fg-muted)'};"
								></span>
								<span aria-live="polite">
									<Badge variant={progress.live.busy ? 'warning' : 'success'}>
										{progress.live.busy ? 'busy' : 'idle'}
									</Badge>
								</span>
								<span class="text-body-sm font-semibold">
									{progress.live.phase ?? progress.live.state}
								</span>
							</div>
							<div class="flex items-center gap-2 text-body-sm justify-end">
								<span class="tabular-nums">
									{(progress.live.prompt_processed ?? 0).toLocaleString()} / {(progress.live.prompt_total ?? progress.live.prompt_tokens ?? 0).toLocaleString()} tokens
								</span>
								<span class="text-muted-foreground">{progress.readPct}%</span>
								<span class="text-fg-info font-semibold">prefill</span>
							</div>
							<div class="flex items-center gap-2 text-body-sm justify-end">
								<span class="tabular-nums">
									{(progress.live.generated ?? 0).toLocaleString()} / {progress.live.max_output_tokens?.toLocaleString() ?? '—'} tokens
								</span>
								<span class="text-muted-foreground">{progress.genPct}%</span>
								<span class="text-fg-success font-semibold">decode</span>
							</div>
							<div class="flex items-center gap-2 text-body-sm justify-end text-muted-foreground">
								<span class="tabular-nums">
									{(progress.live.prompt_tokens ?? 0).toLocaleString()} / {(snapshot?.engine?.max_context ?? 0).toLocaleString()} context
								</span>
							</div>
						</div>
					</div>
				</div>

				<!-- Cumulative tokens -->
				<div class="card-surface rounded-xl p-4 flex flex-col gap-3">
					<h2 class="text-label font-semibold">Cumulative tokens</h2>
					<div class="text-heading tabular-nums">{fmtCount(snapshot.totals.prompt_tokens + snapshot.totals.output_tokens)}</div>
					<div class="grid grid-cols-2 gap-2 text-body-sm">
						<div class="flex flex-col">
							<span class="text-caption text-muted-foreground">Prefilled</span>
							<span class="font-semibold tabular-nums">{fmtCount(snapshot.totals.prompt_tokens - snapshot.totals.cached_tokens)}</span>
						</div>
						<div class="flex flex-col">
							<span class="text-caption text-muted-foreground">Cached</span>
							<span class="font-semibold tabular-nums">{fmtCount(snapshot.totals.cached_tokens)}</span>
						</div>
						<div class="flex flex-col">
							<span class="text-caption text-muted-foreground">Decoded</span>
							<span class="font-semibold tabular-nums">{fmtCount(snapshot.totals.output_tokens)}</span>
						</div>
						<div class="flex flex-col">
							<span class="text-caption text-muted-foreground">Cache usage</span>
							<span class="font-semibold tabular-nums">
								{snapshot.totals.prompt_tokens > 0
									? ((snapshot.totals.cached_tokens / snapshot.totals.prompt_tokens) * 100).toFixed(1) + '%'
									: '—'}
							</span>
						</div>
					</div>
				</div>
			</div>
		{/if}

		<section class="card-surface rounded-xl p-4 flex flex-col gap-3">
			<div class="flex items-center gap-3 flex-wrap">
				<h2 class="text-label font-semibold">Recent activity</h2>
				<Select onValueChange={(value) => (logFilter = value)} type="single" value={logFilter}>
					<SelectTrigger class="h-8 rounded-md px-3 text-body-sm">
						{logFilter || 'All'}
					</SelectTrigger>
					<SelectContent>
						<SelectItem label="All" value="">All</SelectItem>
						<SelectItem label="Errors" value="error">Errors</SelectItem>
						<SelectItem label="Disconnects" value="disconnect">Disconnects</SelectItem>
						<SelectItem label="Rejected" value="rejected">Rejected</SelectItem>
					</SelectContent>
				</Select>
				<Input
					bind:value={logQuery}
					class="h-8 rounded-md px-3 text-body-sm"
					placeholder="id or message..."
					type="search"
				/>
				<span class="text-caption text-muted-foreground tabular-nums ml-auto">{logCounts}</span>
			</div>
			{#if logEntries.length}
				<div class="flex flex-col gap-1">
					{#each logEntries as r (r.id)}
						<div class="flex items-baseline gap-3 text-caption">
							<span class="text-muted-foreground tabular-nums shrink-0">{timeLabel(r.time)}</span>
							<Badge variant={finishVariant(r.finish)}>{r.finish}</Badge>
							<span class="text-muted-foreground truncate shrink-0" title={r.id}>{r.id}</span>
							<span class="text-fg-danger break-words min-w-0">{r.error_message || '(no message)'}</span>
						</div>
					{/each}
				</div>
			{:else}
				<Empty>
					<EmptyHeader>
						<EmptyTitle class="text-body-sm">No log entries</EmptyTitle>
						<EmptyDescription class="text-caption">
							Errors, disconnects and rejections will appear here.
						</EmptyDescription>
					</EmptyHeader>
				</Empty>
			{/if}
		</section>

		<div class="card-surface rounded-xl overflow-x-auto">
			<Table>
				<TableHeader>
					<TableRow>
						<TableHead>id</TableHead>
						<TableHead>conv</TableHead>
						<TableHead>key</TableHead>
						<TableHead>time</TableHead>
						<TableHead>finish</TableHead>
						<TableHead class="text-right">prompt</TableHead>
						<TableHead class="text-right">cached</TableHead>
						<TableHead class="text-right">output</TableHead>
						<TableHead class="text-right">prefill tok/s</TableHead>
						<TableHead class="text-right">tok/s</TableHead>
						<TableHead class="text-right">wall s</TableHead>
					</TableRow>
				</TableHeader>
				<TableBody>
					{#each snapshot.requests.slice(0, REQUEST_LIMIT) as r (r.id)}
						<TableRow>
							<TableCell class="text-muted-foreground max-w-[120px] truncate" title={r.id}>
								<code class="rounded bg-muted px-1 py-0.5 text-caption">{(r.id || '').replace(/^chatcmpl-/, '').slice(0, 12)}</code>
							</TableCell>
							<TableCell class="text-muted-foreground max-w-[140px] truncate" title={r.conversation_id ?? ''}>
								<code class="rounded bg-muted px-1 py-0.5 text-caption">{trunc(r.conversation_id)}</code>
							</TableCell>
							<TableCell class="text-muted-foreground max-w-[140px] truncate" title={r.cache_key ?? ''}>
								<code class="rounded bg-muted px-1 py-0.5 text-caption">{trunc(r.cache_key)}</code>
							</TableCell>
							<TableCell class="tabular-nums">{timeLabel(r.time)}</TableCell>
							<TableCell><Badge variant={finishVariant(r.finish)}>{r.finish}</Badge></TableCell>
							<TableCell class="text-right tabular-nums">{r.prompt_tokens}</TableCell>
							<TableCell class="text-right tabular-nums">
								{#if r.cached_tokens === 0}
									<div class="flex flex-col items-end">
										<span class="text-fg-danger" aria-label="0 tokens cached, full re-read">{r.cached_tokens}</span>
										<span class="text-caption text-muted-foreground">{coldCause(r, snapshot.requests)}</span>
									</div>
								{:else}
									{r.cached_tokens}
								{/if}
							</TableCell>
							<TableCell class="text-right tabular-nums">{r.output_tokens}</TableCell>
							<TableCell class="text-right tabular-nums text-fg-info">{fmt(r.prefill_tok_s, 1)}</TableCell>
							<TableCell class="text-right tabular-nums text-fg-success">{fmt(r.decode_tok_s, 1)}</TableCell>
							<TableCell class="text-right tabular-nums">{fmt(r.duration_s, 2)}</TableCell>
						</TableRow>
					{/each}
				</TableBody>
			</Table>
		</div>

		<div class="flex items-center justify-between text-caption text-muted-foreground pt-2">
			<span>Updated {lastUpdated || '—'}</span>
			<span>Auto-refresh every {POLL_MS / 1000} s</span>
		</div>
	{:else}
		<Empty>
			<EmptyHeader>
				<EmptyTitle class="text-body-sm">Loading metrics</EmptyTitle>
				<EmptyDescription class="text-caption">Waiting for the first snapshot...</EmptyDescription>
			</EmptyHeader>
		</Empty>
	{/if}
</div>

<style>
	.citron-juice {
		transition: transform 300ms;
	}

	.citron-leaf {
		transition: fill 400ms;
	}

	.citron-drop {
		animation: citron-fall var(--drop-dur, 1.5s) ease-in infinite;
		animation-play-state: var(--drop-state, running);
	}

	@keyframes citron-fall {
		0% {
			transform: translateY(0);
			opacity: 0;
		}
		15% {
			opacity: 1;
		}
		80% {
			opacity: 1;
		}
		100% {
			transform: translateY(20px);
			opacity: 0;
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.citron-juice,
		.citron-leaf {
			transition: none;
		}

		.citron-drop {
			animation: none;
			opacity: 0.6;
		}
	}
</style>