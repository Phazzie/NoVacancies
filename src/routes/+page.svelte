<script lang="ts">
	import { onMount } from 'svelte';
	import { goto } from '$app/navigation';
	import { gameStore } from '$lib/game';
	import { getSafeActiveStoryCartridge } from '$lib/stories';
	import { selectStoryPresentation } from '$lib/stories/selectors';

	interface ReadinessCheck {
		id: string;
		label: string;
		ok: boolean;
		details: string;
		weight: number;
	}

	interface ReadinessPayload {
		score: number;
		status: 'ready' | 'almost' | 'blocked';
		summary: string;
		checks: ReadinessCheck[];
		activeCartridge: {
			id: string;
			title: string;
			version: string;
		};
		imageGeneration: {
			attempts: number;
			successes: number;
			failures: number;
			averageLatencyMs: number | null;
			topRecentFailureCategories: Array<{ category: string; count: number }>;
			humanDiagnostics: string[];
		};
		updatedAt: string;
	}

	const activeStory = getSafeActiveStoryCartridge();
	const homeStoryTitle = activeStory?.title ?? 'Story Configuration Blocked';
	const presentation = selectStoryPresentation(activeStory, {
		metaDescription: 'Active story unavailable in home fallback mode.',
		shellKicker: 'Story engine / configuration blocked',
		homeKicker: 'Interactive fiction / configuration blocked',
		homeSubtitle: 'Check Story Selection',
		homeTagline:
			'The app could not resolve the selected story cartridge. Use settings to inspect configuration.',
		homeSupportCopy:
			'Until a valid story is selected, runtime and visible branding cannot stay in sync.',
		storyBriefItems: [
			'Builder and play routes stay available for troubleshooting.',
			'Check settings to configure the active story.'
		]
	});
	const isNoVacancies = activeStory?.id === 'no-vacancies';
	let readiness: ReadinessPayload | null = null;
	let readinessError = '';
	let readinessLoading = false;
	const pipelineCheckId = 'image_pipeline_status';

	async function loadReadiness(): Promise<void> {
		readinessError = '';
		readinessLoading = true;
		try {
			const response = await fetch('/api/demo/readiness');
			if (!response.ok) {
				const body = (await response.json().catch(() => ({ error: 'Failed to load readiness' }))) as {
					error?: string;
				};
				throw new Error(body.error || 'Failed to load readiness');
			}
			readiness = (await response.json()) as ReadinessPayload;
		} catch (error) {
			readiness = null;
			readinessError = error instanceof Error ? error.message : 'Failed to load readiness';
		} finally {
			readinessLoading = false;
		}
	}

	onMount(() => {
		void loadReadiness();
	});

	$: failingChecks = readiness?.checks?.filter((check) => !check.ok) ?? [];
	$: pipelineCheck = readiness?.checks?.find((check) => check.id === pipelineCheckId) ?? null;

	function beginStory(): void {
		gameStore.clearError();
		goto('/play');
	}
</script>

<div class="home-page mo-home">
	<header class="mo-page-head">
		<p class="mo-kicker">{isNoVacancies ? 'Room 6 · back of the door' : presentation.homeKicker}</p>
		<h1 class="mo-title">{homeStoryTitle}</h1>
		<p class="mo-sub">{presentation.homeTagline}</p>
	</header>

	<div class="mo-home-grid">
		{#if isNoVacancies}
			<!-- The laminated notice every motel screws to the door. Printed rules are the motel's;
			     the ballpoint notes are what the room actually runs on, taken from story canon. -->
			<article class="mo-notice" aria-labelledby="notice-title">
				<span class="mo-screw mo-screw-tl" aria-hidden="true"></span>
				<span class="mo-screw mo-screw-tr" aria-hidden="true"></span>
				<span class="mo-screw mo-screw-bl" aria-hidden="true"></span>
				<span class="mo-screw mo-screw-br" aria-hidden="true"></span>
				<h2 class="mo-notice-title" id="notice-title">Notice to guests</h2>
				<p class="mo-notice-sub">Room 6 · Please read before you unpack</p>
				<ol class="mo-rules">
					<li>
						<span class="mo-rule">Daily rate $65.00, payable at the front desk by 11:00 AM.</span>
						<span class="mo-pen">$47 on hand. Clock says 6:47.</span>
					</li>
					<li>
						<span class="mo-rule">Registered guests only.</span>
						<span class="mo-pen">Registered: 1. Sleeping here: 4.</span>
					</li>
					<li>
						<span class="mo-rule">Quiet hours 10 PM to 8 AM.</span>
						<span class="mo-pen">Trina wakes up hourly for snack cakes.</span>
					</li>
					<li>
						<span class="mo-rule">No illegal substances on the premises.</span>
						<span class="mo-pen">Everybody in here is using. She's the only one paying rent.</span>
					</li>
					<li>
						<span class="mo-rule">Housekeeping available on request.</span>
						<span class="mo-pen">She is housekeeping.</span>
					</li>
					<li>
						<span class="mo-rule mo-rule-struck">Management is not responsible for lost items.</span>
						<span class="mo-pen">Lost this week: credit for all of it.</span>
					</li>
					<li>
						<span class="mo-rule">No refunds.</span>
						<span class="mo-pen">The bill got paid, but respect is still in collections.</span>
					</li>
				</ol>
				<p class="mo-notice-foot">Thank you for staying with us. — Management</p>
			</article>

			<section class="mo-register" aria-labelledby="register-title">
				<h2 class="mo-register-title" id="register-title">Guest register · Room 6</h2>
				<table class="mo-register-table">
					<thead>
						<tr>
							<th scope="col">Guest</th>
							<th scope="col">Paid by</th>
							<th scope="col">Desk notes</th>
						</tr>
					</thead>
					<tbody>
						<tr>
							<td data-label="Guest">Sydney, 44</td>
							<td data-label="Paid by">Sydney</td>
							<td data-label="Desk notes">Up first. Three to five phones going.</td>
						</tr>
						<tr>
							<td data-label="Guest">Oswaldo</td>
							<td data-label="Paid by">Sydney</td>
							<td data-label="Desk notes">Asleep. Rides five miles for strangers.</td>
						</tr>
						<tr>
							<td data-label="Guest">Trina</td>
							<td data-label="Paid by">Sydney</td>
							<td data-label="Desk notes">On the floor. Hit six hundred, forgot who opened the door.</td>
						</tr>
						<tr>
							<td data-label="Guest">Dex</td>
							<td data-label="Paid by">Sydney, in secrets</td>
							<td data-label="Desk notes">Visitor. Repeats everything he hears.</td>
						</tr>
					</tbody>
				</table>
				<p class="mo-register-foot">Room registered to: Sydney. Thanked by: nobody.</p>
			</section>
		{:else}
			<section class="mo-register">
				<p class="mo-sub">{presentation.homeSupportCopy}</p>
			</section>
		{/if}

		<section class="mo-sticky story-brief" aria-labelledby="sec-how">
			<h2 class="mo-sticky-title" id="sec-how">How the stay works</h2>
			<ul>
				{#if isNoVacancies}
					<li>Each turn the AI writes one scene of Sydney's morning. You pick what she does (keys 1, 2, 3).</li>
					<li>Every choice posts to her guest folio: who sees it, who fights her, how tired she gets.</li>
					<li>There are four ways to check out. Most of them still leave her the bill.</li>
				{:else}
					{#each presentation.storyBriefItems as item}
						<li>{item}</li>
					{/each}
				{/if}
			</ul>
			<div class="mo-actions">
				<button class="mo-key-btn" on:click={beginStory}>
					{isNoVacancies ? 'Unlock Room 6' : 'Begin Story'}
				</button>
				<a class="mo-link-btn" href="/builder">Write your own story</a>
				<a class="mo-link-btn" href="/settings">Settings</a>
			</div>
		</section>
	</div>

		<footer class="mo-desk-status" data-testid="home-readiness">
			<div class="mo-desk-head">
				<p><strong>Front desk status.</strong> For whoever is running the night shift.</p>
				<button class="mo-link-btn mo-link-btn-sm" on:click={loadReadiness} disabled={readinessLoading}>
					{readinessLoading ? 'Checking...' : 'Check again'}
				</button>
			</div>
			{#if readinessError}
				<p class="error-banner">{readinessError}</p>
			{:else if !readiness}
				<p>Checking the desk...</p>
			{:else}
				<p data-testid="home-readiness-summary">
					<strong>{readiness.status.toUpperCase()}</strong>
					<span>{readiness.score}%</span>
					<span>v{readiness.activeCartridge.version}</span>
					<span>{readiness.summary}</span>
				</p>
				<dl>
					<div data-testid="home-active-cartridge">
						<dt>Active cartridge</dt>
						<dd>{readiness.activeCartridge.title} ({readiness.activeCartridge.id})</dd>
					</div>
					<div data-testid="home-active-story">
						<dt>Active story</dt>
						<dd>{homeStoryTitle}</dd>
					</div>
					<div data-testid="home-image-generation">
						<dt>Image generation</dt>
						<dd>
							{readiness.imageGeneration.successes}/{readiness.imageGeneration.attempts} successful
							{#if readiness.imageGeneration.averageLatencyMs !== null}
								· avg {readiness.imageGeneration.averageLatencyMs}ms
							{/if}
						</dd>
					</div>
					{#if pipelineCheck}
						<div data-testid="home-image-pipeline">
							<dt>Image pipeline</dt>
							<dd>{pipelineCheck.details}</dd>
						</div>
					{/if}
				</dl>
				{#if readiness.imageGeneration.humanDiagnostics.length}
					<ul aria-live="polite">
						{#each readiness.imageGeneration.humanDiagnostics as line}
							<li>{line}</li>
						{/each}
					</ul>
				{/if}
				{#if failingChecks.length > 0}
					<ul>
						{#each failingChecks as check}
							<li><strong>{check.label}:</strong> {check.details}</li>
						{/each}
					</ul>
				{/if}
			{/if}
		</footer>
</div>
