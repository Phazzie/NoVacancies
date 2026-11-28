<script lang="ts">
	import { onMount } from 'svelte';
	import { browser } from '$app/environment';
	import { page } from '$app/stores';
	import '../app.css';
	import '../motel.css';
	import { registerPwaServiceWorker } from '$lib/client/pwa';
	import { getSafeActiveStoryCartridge } from '$lib/stories';
	import { selectStoryPresentation } from '$lib/stories/selectors';
	import { initPosthog, capturePageview, identifyUser } from '$lib/client/analytics/posthog';
	import { env } from '$env/dynamic/public';
	import type { LayoutData } from './$types';

	export let data: LayoutData;

	const activeStory = getSafeActiveStoryCartridge();
	const shellStoryTitle = activeStory?.title ?? 'Story Configuration Blocked';
	const isNoVacancies = activeStory?.id === 'no-vacancies';
	// The sign's "NO" is its own tube so it can flicker; other cartridges get a plain sign.
	const signTitle = isNoVacancies ? 'Vacancies' : shellStoryTitle;
	const shellPresentation = selectStoryPresentation(activeStory, {
		metaDescription:
			'The selected story cartridge could not be loaded. Check the demo readiness panel for configuration details.',
		shellKicker: 'Story engine / configuration blocked',
		homeKicker: 'Interactive fiction / configuration blocked',
		homeSubtitle: 'Check Story Selection',
		homeTagline: 'Unable to resolve active story cartridge.',
		homeSupportCopy: 'Visible shell copy is running in fallback mode until configuration is fixed.',
		storyBriefItems: ['Check Story Selection in settings to resolve cartridge configuration.']
	});

	// Nav items are the room's key tags; route names are what tests and links rely on.
	const navItems = [
		{ href: '/', tag: '0', label: 'The Door' },
		{ href: '/play', tag: '6', label: 'Room 6' },
		{ href: '/ending', tag: '11', label: 'Checkout' },
		{ href: '/builder', tag: 'B', label: 'Builder' },
		{ href: '/settings', tag: 'S', label: 'Settings' }
	];

	// Track the last pathname we sent a pageview for to avoid double-firing on initial load.
	let lastTrackedPath = '';

	onMount(() => {
		registerPwaServiceWorker();

		// Initialise PostHog. No-op when PUBLIC_POSTHOG_API_KEY is absent.
		initPosthog(env.PUBLIC_POSTHOG_API_KEY);

		// Capture the initial pageview.
		lastTrackedPath = $page.url.pathname;
		capturePageview($page.url.pathname);

		// If a session user is known at load time, identify them in PostHog so
		// events are attributed correctly from the first interaction.
		if (data.sessionUser) {
			identifyUser(data.sessionUser.userId, { role: data.sessionUser.role });
		}
	});

	// Capture subsequent client-side navigations as pageviews.
	$: if (browser && $page.url.pathname !== lastTrackedPath) {
		lastTrackedPath = $page.url.pathname;
		capturePageview($page.url.pathname);
	}
</script>

<svelte:head>
	<title>{shellStoryTitle}</title>
	<meta
		name="description"
		content={shellPresentation.metaDescription}
	/>
</svelte:head>

<div class="app-shell">
	<a class="skip-link" href="#page-content">Skip to content</a>
	<header class="mo-sign-row">
		<a class="mo-sign" href="/" aria-label="{shellStoryTitle}, home">
			<span class="mo-sign-neon" aria-hidden="true">
				{#if isNoVacancies}<span class="mo-sign-no">No</span>{/if}
				<span class="mo-sign-word">{signTitle}</span>
			</span>
			<span class="mo-letterboard" aria-hidden="true">
				{#if isNoVacancies}
					<span>Daily $65</span><span>Checkout 11 AM</span><span>No refunds</span>
				{:else}
					<span>{shellPresentation.shellKicker}</span>
				{/if}
			</span>
		</a>
		<nav class="route-nav mo-keyrack" aria-label="Primary navigation">
			{#each navItems as item, index}
				<a
					href={item.href}
					class="mo-fob mo-fob-{index}"
					class:active={$page.url.pathname === item.href}
					aria-current={$page.url.pathname === item.href ? 'page' : undefined}
				>
					<span class="mo-fob-tag" aria-hidden="true">{item.tag}</span>
					<span>{item.label}</span>
				</a>
			{/each}
			{#if $page.url.pathname === '/debug'}
				<a href="/debug" class="mo-fob mo-fob-5 active" aria-current="page">
					<span class="mo-fob-tag" aria-hidden="true">D</span>
					<span>Debug</span>
				</a>
			{/if}
			{#if data.sessionUser}
				<form method="POST" action="/api/auth/logout" class="sign-out-form">
					<button type="submit" class="sign-out-btn" title="Signed in as {data.sessionUser.role}">
						Sign out
					</button>
				</form>
			{/if}
		</nav>
	</header>

	<main id="page-content" class="page-frame">
		<slot />
	</main>
</div>

<style>
	.sign-out-form {
		display: contents;
	}

	.sign-out-btn {
		background: none;
		border: 1px solid currentColor;
		border-radius: 3px;
		color: inherit;
		cursor: pointer;
		font-family: inherit;
		font-size: 0.75rem;
		letter-spacing: 0.04em;
		opacity: 0.55;
		padding: 0.2em 0.6em;
		transition: opacity 0.15s;
	}

	.sign-out-btn:hover {
		opacity: 1;
	}
</style>
