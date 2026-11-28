<script lang="ts">
	import { onMount } from 'svelte';
	import { goto } from '$app/navigation';
	import { gameStore } from '$lib/game';
	import { getLessonById } from '$lib/narrative/lessonsCatalog';
	import type { Scene, StoryThreads } from '$lib/contracts';
	import { getSafeActiveStoryCartridge } from '$lib/stories';

	// The folio and room details describe No Vacancies' threads; other cartridges get neutral copy.
	const activeStory = getSafeActiveStoryCartridge();
	const isNoVacancies = activeStory?.id === 'no-vacancies';
	const roomName = isNoVacancies ? 'Room 6' : (activeStory?.title ?? 'Story');

	let scene: Scene | null = null;
	let isProcessing = false;
	let error = '';
	let sceneCount = 0;
	let showLessons = true;
	let lessonDetails: ReturnType<typeof getLessonById> | null = null;
	let threads: StoryThreads | null = null;
	const choiceHotkeys = ['1', '2', '3'];

	const unsubscribe = gameStore.subscribe((state) => {
		scene = state.scene;
		isProcessing = state.isProcessing;
		error = state.error;
		sceneCount = state.gameState?.sceneCount || 0;
		threads = state.gameState?.storyThreads ?? null;
		showLessons = state.settings?.showLessons ?? true;
		lessonDetails =
			state.scene?.lessonId && Number.isInteger(state.scene.lessonId)
				? getLessonById(state.scene.lessonId)
				: null;
	});


	async function triggerChoiceByIndex(index: number): Promise<void> {
		if (!scene || isProcessing || index < 0 || index >= scene.choices.length) {
			return;
		}
		const selected = scene.choices[index];
		await choose(selected.id, selected.text);
	}

	function handleChoiceHotkeys(event: KeyboardEvent): void {
		const index = Number(event.key) - 1;
		if (!Number.isInteger(index) || index < 0 || index > 2) return;
		event.preventDefault();
		void triggerChoiceByIndex(index);
	}

	onMount(() => {
		gameStore.initialize();
		window.addEventListener('keydown', handleChoiceHotkeys);

		if (!scene) {
			(async () => {
				try {
					await gameStore.startGame();
				} catch {
					// error already mapped in store
				}
			})();
		}

		return () => {
			window.removeEventListener('keydown', handleChoiceHotkeys);
			unsubscribe();
		};
	});

	async function choose(choiceId: string, choiceText: string): Promise<void> {
		try {
			const result = await gameStore.choose(choiceId, choiceText);
			if (result.isEnding) {
				await goto('/ending');
			}
		} catch {
			// store captures message
		}
	}

	async function restartRun(): Promise<void> {
		if (isProcessing) return;
		try {
			await gameStore.startGame();
		} catch {
			// store captures message
		}
	}

	// Story threads posted as lines on the guest folio. Scales mirror the translation tables in
	// stories/no-vacancies/context.ts (0-3 for most, 0-5 for exhaustion).
	interface FolioLine {
		label: string;
		value: number;
		max: number;
		note: string;
	}

	function folioLines(t: StoryThreads): FolioLine[] {
		return [
			{ label: 'She sees it clearly', value: t.sydneyRealization, max: 3, note: '"can\'t" vs "won\'t"' },
			{ label: 'Oswaldo notices', value: t.oswaldoAwareness, max: 3, note: 'her work, as work' },
			{ label: 'Fights with Oswaldo', value: t.oswaldoConflict, max: 3, note: 'posted to the room' },
			{ label: 'Trouble with Trina', value: t.trinaTension, max: 3, note: 'floor space, snack cakes' },
			{ label: 'Dex repeating things', value: t.dexTriangulation, max: 3, note: 'her secrets, resold' },
			{ label: 'Exhaustion', value: t.exhaustionLevel, max: 5, note: 'interest on every favor' }
		];
	}

	function clamp(value: number, max: number): number {
		return Math.max(0, Math.min(max, Math.round(value)));
	}

	function imagePath(): string {
		return gameStore.getImagePath(scene?.imageKey, scene?.sceneId);
	}
</script>

{#if !scene}
	<section class="mo-waiting">
		{#if error}
			<div class="mo-hanger" aria-hidden="true">
				<span class="mo-hanger-hole"></span>
				<span class="mo-hanger-text">Do not disturb</span>
			</div>
			<div>
				<p class="mo-kicker">{roomName} · nobody's answering</p>
				<h2 class="mo-title">{roomName}</h2>
				<p class="mo-sub">
					The story couldn't get through the door, so no scene was written. Nothing in the room
					changed.
				</p>
				<p class="error-banner">{error}</p>
				<div class="mo-actions">
					<a class="mo-link-btn" href="/settings">Settings</a>
					<a class="mo-link-btn" href="/debug">Debug log</a>
				</div>
			</div>
		{:else}
			<div>
				<p class="mo-kicker">{roomName}</p>
				<h2 class="mo-title">{roomName}</h2>
				<ul class="mo-waiting-lines" aria-live="polite">
					{#if isNoVacancies}
						<li>6:47 AM.</li>
						<li>Three phones buzzing on the nightstand.</li>
					{/if}
					<li>Writing the next scene<span class="mo-cursor" aria-hidden="true"></span></li>
				</ul>
			</div>
		{/if}
	</section>
{:else}
	<article class="mo-room" data-testid="play-command-deck">
		<header class="mo-room-head">
			<div>
				<p class="mo-kicker">{isNoVacancies ? 'Room 6 · daily rate, due by 11' : roomName}</p>
				<h2 class="mo-title">{roomName}</h2>
				<p class="mo-sub">Pick what happens next · scene {sceneCount}</p>
			</div>
			<div class="mo-actions">
				<button class="mo-link-btn mo-link-btn-sm" on:click={restartRun} disabled={isProcessing}>
					Start the day over
				</button>
				<a class="mo-link-btn mo-link-btn-sm" href="/debug">Debug log</a>
			</div>
		</header>

		{#if error}
			<p class="error-banner">{error}</p>
		{/if}

		<div class="mo-room-grid">
			<div class="mo-room-main">
				<figure class="mo-tv">
					<div class="mo-tv-screen">
						<img src={imagePath()} alt="Scene {sceneCount}{isNoVacancies ? ': the motel room' : ''}" />
					</div>
					<figcaption class="mo-tv-caption">
						<span>CH {String(sceneCount).padStart(2, '0')}</span>
						<span data-testid="mode-pill">AI-written</span>
					</figcaption>
				</figure>

				<div class="mo-notepad">
					<p class="mo-letterhead" aria-hidden="true">
						{isNoVacancies ? 'No Vacancies Motor Inn · Room 6' : roomName}
					</p>
					<div class="scene-text">{scene.sceneText}</div>
				</div>

				{#if showLessons && scene.lessonId}
					<aside class="mo-under-door" aria-label="Note under the door">
						<p class="mo-under-door-title">
							Slipped under the door · #{scene.lessonId}{#if lessonDetails}: {lessonDetails.title}{/if}
						</p>
						{#if lessonDetails}
							<p class="mo-under-door-quote">{lessonDetails.quote}</p>
							<p class="mo-under-door-body">{lessonDetails.insight}</p>
						{/if}
					</aside>
				{/if}

				{#if scene.choices.length === 0}
					<div class="mo-actions">
						<a class="mo-key-btn" href="/ending">Go to checkout</a>
					</div>
				{:else}
					<section class="mo-choices" aria-labelledby="choices-head">
						<div class="mo-choices-head">
							<span id="choices-head">What she does next</span>
							<span>Keys 1 / 2 / 3</span>
						</div>
						<div class="mo-choices-list">
							{#each scene.choices as choice, index}
								<button
									class="choice-btn mo-fob-choice mo-fob-{index}"
									on:click={() => triggerChoiceByIndex(index)}
									disabled={isProcessing}
								>
									<span class="choice-hotkey" aria-hidden="true">{choiceHotkeys[index]}</span>
									<span class="choice-copy">{choice.text}</span>
								</button>
							{/each}
						</div>
						{#if isProcessing}
							<p class="mo-small" aria-live="polite">Writing the next scene...</p>
						{/if}
					</section>
				{/if}
			</div>

			{#if threads && isNoVacancies}
				<aside class="mo-folio" aria-label="Guest folio">
					<p class="mo-folio-head">
						<span>Guest folio</span>
						<span>Room 6 · No. 0647</span>
					</p>
					<p class="mo-folio-guest">Guest: Sydney · Scene {sceneCount}</p>
					{#each folioLines(threads) as line}
						<div class="mo-folio-row">
							<span class="mo-folio-label">{line.label}</span>
							<span
								class="mo-tally"
								class:mo-tally-full={clamp(line.value, line.max) === 5}
								class:mo-tally-zero={clamp(line.value, line.max) === 0}
								role="img"
								aria-label="{clamp(line.value, line.max)} of {line.max}"
							>
								{#each Array(clamp(line.value, line.max)) as _}<i></i>{/each}
							</span>
							<span class="mo-folio-note">{line.note}</span>
						</div>
					{/each}
					<div class="mo-folio-total">
						<span>Daily rate, due 11:00 AM</span>
						<span>$65.00</span>
						{#if threads.moneyResolved}
							<span>Paid</span>
							<span class="mo-pen">by Sydney</span>
						{:else}
							<span>On hand</span>
							<span>$47.00</span>
							<span><strong>Balance due</strong></span>
							<span><strong>$18.00</strong></span>
						{/if}
					</div>
					<div class="mo-folio-rules">
						<strong>House rules she set:</strong>
						{#if threads.boundariesSet.length}
							<ul>
								{#each threads.boundariesSet as boundary}
									<li class="mo-pen">{boundary}</li>
								{/each}
							</ul>
						{:else}
							none yet.
						{/if}
					</div>
					<p class="mo-folio-sign">Guest signature <span aria-hidden="true"></span></p>
				</aside>
			{/if}
		</div>
	</article>
{/if}
