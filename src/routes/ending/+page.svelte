<script lang="ts">
	import { onMount } from 'svelte';
	import { goto } from '$app/navigation';
	import { gameStore } from '$lib/game';
	import type { EndingPayload } from '$lib/game';
	import type { PageData } from './$types';
	import { getSafeActiveStoryCartridge } from '$lib/stories';

	// Checkout statuses and guest lines are No Vacancies copy; other cartridges show stats only.
	const isNoVacancies = getSafeActiveStoryCartridge()?.id === 'no-vacancies';

	export let data: PageData;

	let ending: EndingPayload | null = null;
	let shareUrl = '';
	let shareCopied = false;
	let shareFailed = false;
	let shareUrlVisible = false;

	const unsubscribe = gameStore.subscribe((state) => {
		ending = state.ending as EndingPayload | null;
	});

	onMount(() => {
		gameStore.initialize();
		return () => unsubscribe();
	});

	// Deterministic precedence: active in-memory ending wins; URL params (from SSR load) are fallback.
	$: activeEnding = ending ?? data.urlEnding;

	$: if (activeEnding) {
		const params = new URLSearchParams({
			type: activeEnding.endingType,
			scenes: String(activeEnding.stats.sceneCount),
			lessons: String(activeEnding.stats.lessonsCount),
			duration: String(Math.floor(activeEnding.stats.durationMs / 60_000))
		});
		shareUrl = `${typeof window !== 'undefined' ? window.location.origin : ''}/ending?${params.toString()}`;
	}

	// Each ending read as what the front desk writes on the checkout slip. Lines mirror the
	// ending guidance in stories/no-vacancies/prompts.ts so the slip says what the story meant.
	const CHECKOUT: Record<string, { status: string; line: string; stamp: string; stampSmall: string }> = {
		loop: {
			status: 'Staying over. Same room, same rate.',
			line: 'Nothing changes. She just loses the excuse that it might.',
			stamp: 'Extended',
			stampSmall: 'One more night'
		},
		shift: {
			status: 'House rules changed. New charges posted.',
			line: 'One boundary lands, then the room starts looking for a new loophole.',
			stamp: 'Rate adjusted',
			stampSmall: 'Pending'
		},
		exit: {
			status: 'Checked out. Took the bill with her.',
			line: 'She leaves this room and carries the bill, the withdrawal, and the silence with her.',
			stamp: 'Checked out',
			stampSmall: 'Balance follows guest'
		},
		rare: {
			status: 'He said it out loud. Once.',
			line: 'He names the damage once, then backslides before sunset.',
			stamp: 'Noted',
			stampSmall: 'Resets tomorrow'
		}
	};

	$: finalStatus =
		activeEnding && isNoVacancies ? (CHECKOUT[activeEnding.endingType] ?? null) : null;

	function formatDuration(ms: number): string {
		const seconds = Math.round(ms / 1000);
		if (seconds < 60) return `${seconds}s`;
		const minutes = Math.floor(seconds / 60);
		const remainingSeconds = seconds % 60;
		return `${minutes}m ${remainingSeconds}s`;
	}

	async function playAgain(): Promise<void> {
		await gameStore.startGame();
		await goto('/play');
	}

	async function copyShareUrl(): Promise<void> {
		shareCopied = false;
		shareFailed = false;
		shareUrlVisible = false;

		try {
			await navigator.clipboard.writeText(shareUrl);
			shareCopied = true;
			setTimeout(() => { shareCopied = false; }, 2000);
		} catch {
			// Clipboard unavailable or denied — show URL for manual copy
			shareFailed = true;
			shareUrlVisible = true;
		}
	}
</script>

<section class="mo-checkout-page">
	{#if !activeEnding}
		<div class="mo-slip">
			<p class="mo-slip-head">{isNoVacancies ? 'No Vacancies Motor Inn' : 'Checkout'}</p>
			<h2 class="mo-slip-title">Checkout</h2>
			<p class="mo-slip-line">Nobody has checked out yet. Finish a stay and the desk will print the slip.</p>
			<div class="mo-actions">
				<a class="mo-key-btn" href="/play">Back to the room</a>
				<a class="mo-link-btn" href="/debug">Debug log</a>
			</div>
		</div>
	{:else}
		<div class="mo-slip">
			<p class="mo-slip-head">{isNoVacancies ? 'No Vacancies Motor Inn' : 'Checkout'}</p>
			{#if isNoVacancies}
				<p class="mo-slip-sub">Daily rate · Checkout 11:00 AM · No refunds</p>
			{/if}
			<h2 class="mo-slip-title">Checkout</h2>

			<dl class="mo-slip-rows">
				{#if isNoVacancies}
					<div><dt>Room</dt><dd>6</dd></div>
					<div><dt>Guest</dt><dd>Sydney, 44</dd></div>
				{/if}
				<div><dt>Scenes</dt><dd>{activeEnding.stats.sceneCount}</dd></div>
				<div><dt>Notes under the door</dt><dd>{activeEnding.stats.lessonsCount}</dd></div>
				<div><dt>Time in the room</dt><dd>{formatDuration(activeEnding.stats.durationMs)}</dd></div>
				{#if isNoVacancies}
					<div><dt>Paid by guest</dt><dd>All of it</dd></div>
					<div class="mo-slip-total"><dt>Credit to guest</dt><dd>$0.00</dd></div>
				{/if}
			</dl>

			<div class="mo-slip-status">
				<p class="mo-slip-label">Ending</p>
				<p class="ending-title">{activeEnding.endingType}</p>
				{#if finalStatus}
					<p class="mo-slip-meaning">{finalStatus.status}</p>
					<p class="mo-slip-line">{finalStatus.line}</p>
				{/if}
				{#if finalStatus}
					<p class="mo-stamp" aria-hidden="true">
						{finalStatus.stamp}
						<small>{finalStatus.stampSmall}</small>
					</p>
				{/if}
			</div>
			<p class="mo-slip-thanks" aria-hidden="true">{isNoVacancies ? 'Thank you for staying with us' : ''}</p>
		</div>
		<div class="mo-actions mo-actions-center">
			<button class="mo-key-btn" on:click={playAgain}>Book another night</button>
			<button class="mo-link-btn" on:click={copyShareUrl}>
				{#if shareCopied}Link copied{:else}Copy the receipt (share){/if}
			</button>
			{#if ending}
				<a class="mo-link-btn" href="/play">Back to the room</a>
			{/if}
			<a class="mo-link-btn" href="/debug">Debug log</a>
		</div>
		{#if shareFailed}
			<p class="share-status-error">Couldn't reach your clipboard. Copy the link below:</p>
		{/if}
		{#if shareUrlVisible}
			<div class="share-fallback">
				<p class="share-fallback-label">Shareable copy of this receipt:</p>
				<input
					class="share-fallback-input"
					type="text"
					readonly
					aria-label="Shareable receipt link"
					value={shareUrl}
					on:click={(e) => (e.currentTarget as HTMLInputElement).select()}
				/>
			</div>
		{/if}
	{/if}
</section>
