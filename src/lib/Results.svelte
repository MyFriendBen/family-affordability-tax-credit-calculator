<script lang="ts">
	import type { TaxCredit } from './mfbApi';
	import t, { locale } from '$lib/i18n/i18n-svelte';
	import { onMount } from 'svelte';
	import {
		generateLinks,
		generateMfbLink,
		generateSavingsCollaborativeLink,
		getRemoteHelpLink,
		type Links
	} from './whiteLabelData';
	import { page } from '$app/stores';
	import FileInPersonQuiz from './FileInPersonQuiz.svelte';

	export let taxCredits: TaxCredit[];
	export let yearlyIncome: number = 0;
	export let isCareWorker: boolean = false;

	let showQuiz = false;

	let total = 0;
	$: total = taxCredits.reduce((acc, credit) => acc + credit.value, 0);

	const formatNumber = new Intl.NumberFormat('en-US', {
		style: 'currency',
		currency: 'USD',
		trailingZeroDisplay: 'stripIfInteger',
		maximumFractionDigits: 0
	}).format;

	let eligbleCredits: TaxCredit[] = [];

	$: eligbleCredits = taxCredits
		.filter((credit) => credit.value > 0)
		.sort((a, b) => b.value - a.value);

	// The API checks the program is on last year's tax year; the years here follow
	// today's date, as the MyFriendBen results page does.
	const currentYear = new Date().getFullYear();
	const taxYears = { priorYear: String(currentYear - 1), currentYear: String(currentYear) };

	let container: HTMLElement;
	let inPersonSection: HTMLElement;

	onMount(() => {
		container.scrollIntoView({ behavior: 'smooth', block: 'start' });
	});

	let whiteLabel = $page.params.whiteLabel;
	let links: Links;
	$: {
		links = generateLinks($locale, whiteLabel);
	}

	let mfbLink = generateMfbLink($locale, whiteLabel);

	function handleSavingsCollaborativeClick(event: MouseEvent) {
		event.preventDefault();
		const link = generateSavingsCollaborativeLink($locale);
		window.open(link, '_blank');
	}

	function handleFileInPersonClick(event: MouseEvent) {
		event.preventDefault();
		showQuiz = true;
		// Give Svelte a tick to render the quiz, then scroll to it
		setTimeout(() => {
			inPersonSection?.scrollIntoView({ behavior: 'smooth', block: 'start' });
		}, 0);
	}
</script>

<div class="container" bind:this={container}>
	<h2 class="benefits-header">
		<div class="primary-heading results-heading">{$t.RESULTS.TITLE_START()}</div>
		{#if $locale === 'es'}
			<div class="primary-heading results-heading">
				{$t.RESULTS.TITLE_MIDDLE(formatNumber(total))}
			</div>
		{/if}
		<div class="primary-heading results-heading">{$t.RESULTS.TITLE_END(formatNumber(total))}</div>
	</h2>

	{#if eligbleCredits.length > 0}
		<div class="results-lists">
			<div class="section tax-values">
				<h3 class="secondary-heading">{$t.RESULTS.CREDITS_FOUND_TITLE(eligbleCredits.length)}</h3>
				<ul>
					{#each eligbleCredits as credit}
						<li>
							{$t.RESULTS.CREDIT_NAMES[credit.id]()}
							{formatNumber(credit.value)}
							{#if credit.isPriorTaxYear}
								<p class="credit-warning">{$t.RESULTS.PRIOR_TAX_YEAR_WARNING(taxYears)}</p>
							{/if}
						</li>
					{/each}
				</ul>
			</div>
		</div>
	{/if}

	<p class="disclaimer">* {$t.RESULTS.DISCLAIMER()}</p>

	<div class="section links">
		<h3 class="primary-heading ways-to-file">{$t.RESULTS.FILE_FOR_FREE.TITLE()}</h3>

		<!-- FILE IN-PERSON: Button transforms to header when expanded -->
		{#if showQuiz}
			<div class="in-person-expanded" bind:this={inPersonSection}>
				<div class="in-person-header-row">
					<h4 class="in-person-header">{$t.RESULTS.FILE_FOR_FREE.IN_PERSON()}</h4>
					<button type="button" class="close-button" on:click={() => (showQuiz = false)}>
						{$t.FILE_IN_PERSON_QUIZ.CLOSE_BUTTON()}
					</button>
				</div>
				<FileInPersonQuiz
					{yearlyIncome}
					{isCareWorker}
					{whiteLabel}
					onClose={() => (showQuiz = false)}
				/>
			</div>
		{:else}
			<div class="link-container">
				<a href={links.fileOnline} target="_blank" class="primary-button"
					>{$t.RESULTS.FILE_FOR_FREE.ONLINE_DIY()}</a
				>
			</div>
			<div class="link-container">
				<a href={getRemoteHelpLink()} target="_blank" class="primary-button"
					>{$t.RESULTS.FILE_FOR_FREE.REMOTE_HELP()}</a
				>
			</div>
			<div class="link-container">
				<button type="button" class="primary-button" on:click={handleFileInPersonClick}
					>{$t.RESULTS.FILE_FOR_FREE.IN_PERSON()}</button
				>
			</div>
		{/if}

		<h3 class="primary-heading other-filing-options ways-to-file">
			{$t.RESULTS.OTHER_FILING_OPTIONS.TITLE()}
		</h3>
		<div class="link-container">
			<a href={links.paidFiling} target="_blank" class="primary-button"
				>{$t.RESULTS.OTHER_FILING_OPTIONS.PAID()}</a
			>
		</div>
		<div class="link-container">
			<a
				href="https://www.freetaxusa.com/?utm_source=get_ahead_colorado"
				target="_blank"
				class="primary-button">{$t.RESULTS.OTHER_FILING_OPTIONS.FREE_TAX_USA()}</a
			>
		</div>
	</div>
</div>

<h2 class="primary-heading">{$t.RESULTS.MFB.TITLE()}</h2>
<p class="mfb-description">{$t.RESULTS.MFB.DESCRIPTION()}</p>
<div class="mfb-link-container">
	<a href={mfbLink} class="primary-button" target="_blank">{$t.RESULTS.MFB.BUTTON()}</a>
</div>

<p class="mfb-description">{$t.RESULTS.SAVINGS_COLLABORATIVE.DESCRIPTION()}</p>
<div class="mfb-link-container">
	<a
		href="https://taxrefund.savingscollaborative.org/"
		class="primary-button"
		on:click={handleSavingsCollaborativeClick}>{$t.RESULTS.SAVINGS_COLLABORATIVE.BUTTON()}</a
	>
</div>

<style>
	.container {
		padding: 1rem;
	}

	h2.benefits-header {
		display: flex;
		gap: 0.5em;
		flex-direction: column;
		width: fit-content;
		margin: 0;
	}

	.results-heading {
		text-align: start;
		width: fit-content;
	}

	.section {
		padding: 1.5em 0;
	}

	div.tax-values {
		padding-bottom: 1rem;
	}

	.links {
		display: flex;
		justify-content: end;
		flex-direction: column;
		gap: 0.5em;
	}

	ul {
		margin: 0;
		font-size: 1.3em;
		padding: 0 1em;
	}

	li {
		padding: 0.2em 0;
	}

	.credit-warning {
		margin: 0.25em 0 0.5em;
		font-size: 0.9em;
		font-style: italic;
	}

	/* .ip-pin-link { */
	/* 	color: var(--primary-color); */
	/* } */

	.link-container,
	.mfb-link-container {
		display: flex;
		justify-content: center;
	}

	.primary-button {
		width: 15em;
		text-align: center;
	}

	.disclaimer {
		padding: 1rem 0;
		margin: 0;
		font-size: 0.9em;
		font-style: italic;
	}

	.mfb-description {
		text-align: center;
	}

	.in-person-expanded {
		padding: 0.5em 0;
	}

	.in-person-header-row {
		display: flex;
		justify-content: space-between;
		align-items: center;
		padding: 0.5em 0;
	}

	.in-person-header {
		color: var(--primary-color);
		background-color: transparent;
		font-size: 1.4em;
		font-weight: bold;
		text-transform: uppercase;
		margin: 0;
	}

	.close-button {
		padding: 0.4em 1em;
		font-size: 0.9em;
		font-weight: bold;
		cursor: pointer;
		text-transform: uppercase;
		font-family: inherit;
		border: 2px solid var(--primary-color);
		background-color: transparent;
		color: var(--primary-color);
	}

	.close-button:hover {
		background-color: var(--primary-color);
		color: white;
	}

	@media (min-width: 80rem) {
		h2.benefits-header {
			flex-wrap: nowrap;
			flex-direction: row;
			justify-content: center;
			gap: 0;
			background-color: var(--secondary-color);
			width: 100%;
		}
		/* .container { */
		/* 	padding: 1rem; */
		/* 	display: grid; */
		/* 	grid-template-rows: 2fr 6fr 1fr; */
		/* 	grid-template-columns: 5fr 5fr; */
		/* } */
		/**/
		/* h2.benefits-header { */
		/* 	grid-row: 1 / span 1; */
		/* 	grid-column: 1 span 1; */
		/* } */
		/**/
		/* .disclaimer { */
		/* 	grid-row: 3 / span 1; */
		/* 	grid-column: 1 / span 2; */
		/* } */
		/**/
		/* .results-lists { */
		/* 	grid-row: 1 / span 2; */
		/* 	grid-column: 2 / span 1; */
		/* 	border: 2px solid var(--primary-color); */
		/* 	padding: 1em; */
		/* } */
		/**/
		/* .links { */
		/* 	grid-row: 2 / span 1; */
		/* 	grid-column: 1 / span 1; */
		/* 	padding-bottom: 0; */
		/* } */
		/**/
		/* .link-container { */
		/* 	justify-content: start; */
		/* } */
		/**/
		/* .ways-to-file { */
		/* 	width: fit-content; */
		/* 	text-align: start; */
		/* } */
		/**/
		/* .other-filing-options { */
		/* 	margin-top: 1em; */
		/* } */
		/**/
		/* .section { */
		/* 	padding: 0; */
		/* } */
	}
</style>
