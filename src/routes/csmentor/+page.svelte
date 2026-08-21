<!-- src/routes/csmentor/+page.svelte -->
<script lang="ts">
	import { onMount } from 'svelte';

	let currentIndex = $state(0);
	let pickerOpen = $state(false);
	let helpOpen = $state(false);

	const slideMeta = [
		{ title: 'The Research in One Sentence', category: 'Introduction' },
		{ title: 'The Problem with Correct / Incorrect', category: 'Problem' },
		{ title: 'Why This Matters', category: 'Motivation' },
		{ title: 'From Grading to Diagnosis', category: 'Approach' },
		{ title: 'Knowledge Graph Role', category: 'Architecture' },
		{ title: 'LLM Role', category: 'Architecture' },
		{ title: 'Adaptive Learning Loop', category: 'System' },
		{ title: 'Mathematical Foundation', category: 'Model' },
		{ title: 'A Concrete Example', category: 'Example' },
		{ title: 'Research Questions', category: 'Evaluation' },
		{ title: 'Evaluation Plan', category: 'Evaluation' },
		{ title: 'Scope & Boundaries', category: 'Scope' },
		{ title: 'Expected Contribution', category: 'Contribution' },
		{ title: 'Closing', category: 'Summary' }
	];

	const totalSlides = slideMeta.length;

	function goToSlide(index: number) {
		if (index < 0 || index >= totalSlides) return;
		currentIndex = index;
	}

	function nextSlide() {
		goToSlide((currentIndex + 1) % totalSlides);
	}

	function prevSlide() {
		goToSlide((currentIndex - 1 + totalSlides) % totalSlides);
	}

	onMount(() => {
		const handleKeyDown = (e: KeyboardEvent) => {
			if (e.key === 'ArrowRight' || e.key === ' ') {
				e.preventDefault();
				nextSlide();
			} else if (e.key === 'ArrowLeft') {
				e.preventDefault();
				prevSlide();
			} else if (e.key === 'Escape') {
				pickerOpen = false;
				helpOpen = false;
			}
		};

		window.addEventListener('keydown', handleKeyDown);

		let touchStartX = 0;
		const handleTouchStart = (e: TouchEvent) => {
			touchStartX = e.changedTouches[0].screenX;
		};
		const handleTouchEnd = (e: TouchEvent) => {
			const touchEndX = e.changedTouches[0].screenX;
			const threshold = 50;
			if (touchEndX < touchStartX - threshold) nextSlide();
			else if (touchEndX > touchStartX + threshold) prevSlide();
		};

		window.addEventListener('touchstart', handleTouchStart, { passive: true });
		window.addEventListener('touchend', handleTouchEnd, { passive: true });

		return () => {
			window.removeEventListener('keydown', handleKeyDown);
			window.removeEventListener('touchstart', handleTouchStart);
			window.removeEventListener('touchend', handleTouchEnd);
		};
	});
</script>

<svelte:head>
	<title>Evaluating Depth of Understanding CS with LLM & Knowledge Graph</title>
	<link rel="preconnect" href="https://fonts.googleapis.com" />
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
	<link
		href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap"
		rel="stylesheet"
	/>
	<link
		rel="stylesheet"
		href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css"
	/>
</svelte:head>

<main class="presentation">
	<!-- ===================== SLIDE 1 ===================== -->
	<div class="slide" class:active={currentIndex === 0}>
		<div class="slide-inner">
			<p class="eyebrow">Group 3 · Research Presentation</p>
			<h1 class="title">
				Evaluating Depth of Understanding<br />
				in Computer Science<br />
				with LLM + Knowledge Graph
			</h1>
			<p class="lead">
				Can an LLM, guided by a custom Knowledge Graph, identify
				<span class="highlight">why</span> a student does not understand a concept and ask the next question
				that reveals the real gap?
			</p>
			<p class="team">Kishanbhai Laxmanbhai Jat &nbsp;·&nbsp; Bochiya Sureshbhai Mulabhai</p>
			<p class="tagline">Evaluating understanding — not merely checking answers.</p>
		</div>
	</div>

	<!-- ===================== SLIDE 2 ===================== -->
	<div class="slide" class:active={currentIndex === 1}>
		<div class="slide-inner">
			<p class="eyebrow">The Core Problem</p>
			<h2>Correct / Incorrect is not enough</h2>

			<div class="two-col">
				<div class="card">
					<h3>What current systems do</h3>
					<ul>
						<li><i class="fa-solid fa-xmark"></i> Correct</li>
						<li><i class="fa-solid fa-xmark"></i> Wrong answer</li>
						<li><i class="fa-solid fa-xmark"></i> Test case failed</li>
					</ul>
					<p class="note">They only judge the final output.</p>
				</div>

				<div class="card accent">
					<h3>What is missing</h3>
					<p>
						A student can fail a Binary Search Tree problem because of a deeper gap in
						<strong>recursion</strong>, <strong>references</strong>, or
						<strong>loop conditions</strong>.
					</p>
					<p class="strong">The visible error is rarely the root cause.</p>
				</div>
			</div>
		</div>
	</div>

	<!-- ===================== SLIDE 3 ===================== -->
	<div class="slide" class:active={currentIndex === 2}>
		<div class="slide-inner">
			<p class="eyebrow">Motivation</p>
			<h2>Why this matters</h2>

			<div class="two-col">
				<div>
					<h3>Surface vs Deep Knowledge</h3>
					<p>
						Surface knowledge looks correct on familiar examples and collapses when the situation
						changes.
					</p>
					<p>
						Deep understanding means the learner can explain, transfer, handle edge cases, and
						justify choices.
					</p>
				</div>
				<div>
					<h3>CS is cumulative</h3>
					<p>A hidden gap in one fundamental concept blocks progress across many later topics.</p>
					<p class="strong">If we only check the answer, we never see the missing link.</p>
				</div>
			</div>
		</div>
	</div>

	<!-- ===================== SLIDE 4 ===================== -->
	<div class="slide" class:active={currentIndex === 3}>
		<div class="slide-inner">
			<p class="eyebrow">Our Approach</p>
			<h2>From grading → diagnostic mentor</h2>

			<ol class="steps">
				<li><span>01</span> Present a question or accept the learner’s question</li>
				<li><span>02</span> Treat the answer as evidence of a mental model</li>
				<li><span>03</span> Identify demonstrated knowledge + missing links</li>
				<li><span>04</span> Trace likely causes through prerequisites</li>
				<li><span>05</span> Ask one focused Socratic follow-up</li>
				<li><span>06</span> Update the learner’s knowledge state</li>
			</ol>
		</div>
	</div>

	<!-- ===================== SLIDE 5 ===================== -->
	<div class="slide" class:active={currentIndex === 4}>
		<div class="slide-inner">
			<p class="eyebrow">Architecture</p>
			<h2>What the Knowledge Graph contributes</h2>

			<div class="mono-box">Binary Search Tree → requires → Recursion → requires → Base Case</div>

			<p class="center-text">
				The graph connects concepts, skills, common misconceptions, evidence patterns, and next
				probes.
			</p>
			<p class="center-text strong">
				It is the structured control layer — explicit, traceable, and testable.
			</p>
		</div>
	</div>

	<!-- ===================== SLIDE 6 ===================== -->
	<div class="slide" class:active={currentIndex === 5}>
		<div class="slide-inner">
			<p class="eyebrow">Architecture</p>
			<h2>What the LLM contributes</h2>

			<div class="two-col">
				<div class="card">
					<h3>Language-level work</h3>
					<ul class="clean">
						<li>Interpreting free-text or code</li>
						<li>Extracting evidence from answers</li>
						<li>Describing misconceptions simply</li>
						<li>Generating natural Socratic questions</li>
					</ul>
				</div>
				<div class="card">
					<h3>Boundary rule</h3>
					<p>
						The LLM selects or phrases <strong>within graph-grounded candidates</strong>.
					</p>
					<p>It must not invent prerequisite chains or redefine mastery.</p>
				</div>
			</div>
		</div>
	</div>

	<!-- ===================== SLIDE 7 ===================== -->
	<div class="slide" class:active={currentIndex === 6}>
		<div class="slide-inner">
			<p class="eyebrow">System Behaviour</p>
			<h2>The Adaptive Learning Loop</h2>
			<p class="subtitle">Answer → Evidence → Next Question</p>

			<div class="two-col">
				<div>
					<h3>What we estimate per answer</h3>
					<ul class="clean">
						<li>Correctness</li>
						<li>Completeness</li>
						<li>Depth</li>
						<li>Confidence</li>
						<li>Specific misconception</li>
					</ul>
				</div>
				<div>
					<h3>Action selection</h3>
					<p>
						Weak prerequisite → simpler diagnostic<br />
						Shallow answer → transfer / why question<br />
						Strong understanding → advanced challenge
					</p>
				</div>
			</div>
		</div>
	</div>

	<!-- ===================== SLIDE 8 ===================== -->
	<div class="slide" class:active={currentIndex === 7}>
		<div class="slide-inner">
			<p class="eyebrow">Model</p>
			<h2>Mathematical Foundation</h2>
			<p class="center-text">Making mastery and uncertainty explicit.</p>

			<div class="mono-box">
				Mastery estimate: m<sub>c</sub> ∈ [0, 1]
			</div>
			<div class="mono-box">
				Bayesian update: P(m<sub>c</sub> | e) ∝ P(e | m<sub>c</sub>) P(m<sub>c</sub>)
			</div>

			<p class="center-text note">
				Next question chosen by Expected Information Gain — the question that reduces uncertainty
				most.
			</p>
		</div>
	</div>

	<!-- ===================== SLIDE 9 ===================== -->
	<div class="slide" class:active={currentIndex === 8}>
		<div class="slide-inner">
			<p class="eyebrow">Concrete Example</p>
			<h2>A small but revealing case</h2>

			<div class="example-box">
				<p><strong>Question:</strong> Explain why a recursive function needs a base case.</p>
				<p>
					<strong>Learner:</strong>
					<em>“The base case makes the function faster because recursion is expensive.”</em>
				</p>
			</div>

			<div class="two-col mt">
				<div class="card bad">
					<h3>Binary grader</h3>
					<p>Marks it entirely wrong. Sees only “incorrect explanation”.</p>
				</div>
				<div class="card good">
					<h3>Our system</h3>
					<p>
						Detects missing termination concept and asks:<br />
						<em>“What happens if every recursive call continues without a stopping condition?”</em>
					</p>
				</div>
			</div>
		</div>
	</div>

	<!-- ===================== SLIDE 10 ===================== -->
	<div class="slide" class:active={currentIndex === 9}>
		<div class="slide-inner">
			<p class="eyebrow">Evaluation</p>
			<h2>Research Questions</h2>

			<ol class="research-q">
				<li>Does graph-grounded diagnosis isolate root causes better than free-form LLMs?</li>
				<li>Does one focused Socratic follow-up improve conceptual transfer?</li>
				<li>Does a custom prerequisite graph make question flow coherent and explainable?</li>
				<li>Can the system avoid solution leakage while still helping learners progress?</li>
				<li>Which mathematical model best represents changing understanding over time?</li>
			</ol>
		</div>
	</div>

	<!-- ===================== SLIDE 11 ===================== -->
	<div class="slide" class:active={currentIndex === 10}>
		<div class="slide-inner">
			<p class="eyebrow">Evaluation</p>
			<h2>Evaluation Plan</h2>

			<div class="two-col">
				<div>
					<h3>Controlled study</h3>
					<p>
						Curate a graph for 8–12 foundational concepts.<br />
						Prepare expert-labelled root causes.<br />
						Compare against plain LLM + binary graders.
					</p>
				</div>
				<div>
					<h3>What we measure</h3>
					<p>
						Diagnosis accuracy · Question quality · Leakage · Latency · Cost<br />
						Immediate performance · Transfer · Delayed retention<br />
						Qualitative failure modes
					</p>
				</div>
			</div>
		</div>
	</div>

	<!-- ===================== SLIDE 12 ===================== -->
	<div class="slide" class:active={currentIndex === 11}>
		<div class="slide-inner">
			<p class="eyebrow">Boundaries</p>
			<h2>Scope & Boundaries</h2>

			<div class="two-col">
				<div class="card">
					<h3>First research focus</h3>
					<p>
						Foundational CS concepts:<br />
						recursion, loops, arrays, references, complexity
					</p>
				</div>
				<div class="card muted">
					<h3>Explicitly out of scope</h3>
					<p>
						Full curriculum · Fully autonomous teacher · Production platform · Perfect psychological
						measurement
					</p>
				</div>
			</div>
		</div>
	</div>

	<!-- ===================== SLIDE 13 ===================== -->
	<div class="slide" class:active={currentIndex === 12}>
		<div class="slide-inner">
			<p class="eyebrow">Contribution</p>
			<h2>What we aim to deliver</h2>

			<ul class="contribution">
				<li>A measurable framework for <strong>root-cause diagnosis</strong></li>
				<li>Knowledge Graph–grounded adaptive questioning</li>
				<li>A learner model that represents uncertainty and mastery</li>
				<li>Zero-leakage Socratic feedback</li>
				<li>Evaluation focused on <strong>depth</strong>, not only correctness</li>
			</ul>
		</div>
	</div>

	<!-- ===================== SLIDE 14 ===================== -->
	<div class="slide" class:active={currentIndex === 13}>
		<div class="slide-inner">
			<h2 class="closing-title">
				Understanding is more than<br />arriving at the right output.
			</h2>
			<p class="closing-text">
				Our goal is to make learning gaps visible, explainable, and actionable.
			</p>
			<p class="team">Thank you</p>
			<p class="tagline">Group 3 · Questions welcome</p>
		</div>
	</div>
</main>

<!-- ===================== BOTTOM DOCK ===================== -->
<nav class="dock">
	<button class="dock-btn" onclick={() => (pickerOpen = true)}>Index</button>

	<div class="dots">
		{#each slideMeta as _, idx}
			<button
				class="dot"
				class:active={idx === currentIndex}
				onclick={() => goToSlide(idx)}
				title="Slide {idx + 1}"
				aria-label="Go to slide {idx + 1}"
			></button>
		{/each}
	</div>

	<div class="counter">{currentIndex + 1} / {totalSlides}</div>

	<button class="dock-btn" onclick={() => (helpOpen = true)} aria-label="Help">
		<i class="fa-regular fa-circle-question"></i>
	</button>
</nav>

<!-- ===================== INDEX MODAL ===================== -->
{#if pickerOpen}
	<div
		class="modal-backdrop"
		role="button"
		tabindex="0"
		aria-label="Close index"
		onclick={() => (pickerOpen = false)}
		onkeydown={(e) => {
			if (e.key === 'Escape' || e.key === 'Enter') pickerOpen = false;
		}}
	>
		<div
			class="modal"
			role="dialog"
			aria-modal="true"
			tabindex="-1"
			onclick={(e) => e.stopPropagation()}
		>
			<div class="modal-header">
				<h3>Table of Contents</h3>
				<button onclick={() => (pickerOpen = false)} aria-label="Close">&times;</button>
			</div>
			<div class="modal-body">
				{#each slideMeta as meta, idx}
					<button
						class="toc-item"
						class:current={idx === currentIndex}
						onclick={() => {
							goToSlide(idx);
							pickerOpen = false;
						}}
					>
						<span class="num">{idx + 1}</span>
						<span>{meta.title}</span>
					</button>
				{/each}
			</div>
		</div>
	</div>
{/if}

<!-- ===================== HELP MODAL ===================== -->
{#if helpOpen}
	<div
		class="modal-backdrop"
		role="button"
		tabindex="0"
		aria-label="Close help"
		onclick={() => (helpOpen = false)}
		onkeydown={(e) => {
			if (e.key === 'Escape' || e.key === 'Enter') helpOpen = false;
		}}
	>
		<div
			class="modal small"
			role="dialog"
			aria-modal="true"
			tabindex="-1"
			onclick={(e) => e.stopPropagation()}
		>
			<h3>Navigation</h3>
			<ul>
				<li><strong>→ / Space</strong> Next slide</li>
				<li><strong>←</strong> Previous slide</li>
				<li><strong>Swipe</strong> Touch navigation</li>
				<li><strong>Esc</strong> Close modals</li>
			</ul>
			<button class="close-btn" onclick={() => (helpOpen = false)}>Close</button>
		</div>
	</div>
{/if}

<style>
	:global(body) {
		margin: 0;
		font-family:
			'Inter',
			system-ui,
			-apple-system,
			sans-serif;
		background: #e8eef5; /* slightly cooler gray for projection */
		color: #0f172a;
		overflow: hidden;
		-webkit-font-smoothing: antialiased;
	}

	.presentation {
		width: 100vw;
		height: 100vh;
		display: flex;
		align-items: center;
		justify-content: center;
		position: relative;
	}

	/* ========== SLIDE ========== */
	.slide {
		position: absolute;
		/* Much larger on big screens */
		width: min(1180px, 92vw);
		height: min(680px, 86vh);
		background: #ffffff;
		border-radius: 1.5rem;
		border: 1px solid #d1d9e6;
		box-shadow: 0 25px 50px -12px rgba(15, 23, 42, 0.12);
		display: none;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		padding: 3.2rem 4rem; /* more generous padding */
		text-align: center;
	}

	.slide.active {
		display: flex;
		animation: enter 0.32s cubic-bezier(0.22, 1, 0.36, 1) forwards;
	}

	@keyframes enter {
		from {
			opacity: 0;
			transform: translateY(12px) scale(0.985);
		}
		to {
			opacity: 1;
			transform: translateY(0) scale(1);
		}
	}

	.slide-inner {
		width: 100%;
		max-width: 980px; /* wider content area */
	}

	/* ========== TYPOGRAPHY ========== */
	.eyebrow {
		font-size: 0.9rem;
		font-weight: 600;
		letter-spacing: 0.14em;
		text-transform: uppercase;
		color: #64748b;
		margin-bottom: 1rem;
	}

	h1.title {
		font-size: clamp(2rem, 3.8vw, 2.85rem);
		font-weight: 700;
		line-height: 1.22;
		letter-spacing: -0.025em;
		margin: 0 0 1.5rem;
		color: #0f172a;
	}

	h2 {
		font-size: clamp(1.75rem, 3.2vw, 2.35rem);
		font-weight: 650;
		letter-spacing: -0.02em;
		margin: 0 0 1.75rem;
		color: #0f172a;
	}

	h3 {
		font-size: 1.15rem;
		font-weight: 600;
		margin: 0 0 0.7rem;
		color: #1e293b;
	}

	.lead {
		font-size: clamp(1.2rem, 1.8vw, 1.35rem);
		line-height: 1.55;
		color: #334155;
		max-width: 780px;
		margin: 0 auto 1.75rem;
	}

	.highlight {
		font-weight: 650;
		color: #0f172a;
		text-decoration: underline;
		text-underline-offset: 5px;
		text-decoration-color: #94a3b8;
		text-decoration-thickness: 2px;
	}

	.team {
		font-size: 1.1rem;
		font-weight: 500;
		color: #475569;
		margin-top: 1.75rem;
	}

	.tagline {
		font-size: 0.9rem;
		font-weight: 600;
		letter-spacing: 0.1em;
		text-transform: uppercase;
		color: #64748b;
		margin-top: 0.85rem;
	}

	.subtitle {
		font-size: 1rem;
		font-weight: 600;
		letter-spacing: 0.08em;
		text-transform: uppercase;
		color: #64748b;
		margin: -1rem 0 1.75rem;
	}

	.center-text {
		text-align: center;
		color: #334155;
		line-height: 1.55;
		font-size: 1.15rem;
		margin: 0.9rem 0;
	}

	.strong {
		font-weight: 650;
		color: #0f172a;
	}

	.note {
		font-size: 1rem;
		color: #64748b;
	}

	/* ========== LAYOUT ========== */
	.two-col {
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 2.5rem;
		text-align: left;
	}

	@media (max-width: 800px) {
		.two-col {
			grid-template-columns: 1fr;
			gap: 1.75rem;
		}
	}

	.card {
		background: #f8fafc;
		border: 1px solid #e2e8f0;
		border-radius: 1rem;
		padding: 1.5rem 1.75rem;
	}

	.card.accent {
		background: #f1f5f9;
	}

	.card.bad {
		background: #fef2f2;
		border-color: #fecaca;
	}

	.card.good {
		background: #f0f9ff;
		border-color: #bae6fd;
	}

	.card.muted {
		background: #f8fafc;
		color: #64748b;
	}

	.card ul {
		list-style: none;
		padding: 0;
		margin: 0.6rem 0 0;
	}

	.card li {
		display: flex;
		align-items: center;
		gap: 0.6rem;
		margin-bottom: 0.5rem;
		color: #475569;
		font-size: 1.05rem;
	}

	.card li i {
		color: #94a3b8;
		font-size: 0.9rem;
	}

	ul.clean {
		list-style: none;
		padding: 0;
		margin: 0;
		text-align: left;
	}

	ul.clean li {
		margin-bottom: 0.55rem;
		color: #334155;
		font-size: 1.08rem;
	}

	/* Steps */
	.steps {
		list-style: none;
		padding: 0;
		margin: 0 auto;
		max-width: 620px;
		text-align: left;
	}

	.steps li {
		display: flex;
		align-items: baseline;
		gap: 1.15rem;
		margin-bottom: 0.85rem;
		font-size: 1.15rem;
		color: #1e293b;
	}

	.steps span {
		font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
		font-size: 0.9rem;
		color: #64748b;
		min-width: 1.8rem;
	}

	/* Mono boxes */
	.mono-box {
		background: #f1f5f9;
		border-radius: 0.9rem;
		padding: 1.15rem 1.75rem;
		font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
		font-size: 1.1rem;
		color: #1e293b;
		margin: 1.25rem auto;
		max-width: 580px;
		border: 1px solid #e2e8f0;
	}

	/* Example */
	.example-box {
		background: #f8fafc;
		border: 1px solid #e2e8f0;
		border-radius: 1rem;
		padding: 1.5rem 1.85rem;
		text-align: left;
		font-size: 1.1rem;
		line-height: 1.55;
	}

	.example-box p {
		margin: 0.4rem 0;
	}

	.mt {
		margin-top: 1.75rem;
	}

	/* Research questions */
	.research-q {
		list-style: none;
		padding: 0;
		margin: 0 auto;
		max-width: 720px;
		text-align: left;
		counter-reset: item;
	}

	.research-q li {
		display: flex;
		gap: 1.1rem;
		margin-bottom: 1rem;
		font-size: 1.15rem;
		color: #1e293b;
		line-height: 1.45;
	}

	.research-q li::before {
		content: counter(item);
		counter-increment: item;
		font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
		font-size: 0.95rem;
		color: #64748b;
		min-width: 1.4rem;
		font-weight: 500;
	}

	/* Contribution */
	.contribution {
		list-style: none;
		padding: 0;
		margin: 0 auto;
		max-width: 580px;
		text-align: left;
	}

	.contribution li {
		margin-bottom: 0.85rem;
		font-size: 1.2rem;
		color: #1e293b;
		padding-left: 1.6rem;
		position: relative;
	}

	.contribution li::before {
		content: '→';
		position: absolute;
		left: 0;
		color: #64748b;
		font-weight: 500;
	}

	/* Closing */
	.closing-title {
		font-size: clamp(1.9rem, 3.6vw, 2.6rem);
		line-height: 1.28;
		margin-bottom: 1.5rem;
		font-weight: 700;
	}

	.closing-text {
		font-size: 1.3rem;
		color: #334155;
		max-width: 580px;
		margin: 0 auto 2.25rem;
		line-height: 1.5;
	}

	/* ========== DOCK ========== */
	.dock {
		position: fixed;
		bottom: 1.75rem;
		left: 50%;
		transform: translateX(-50%);
		display: flex;
		align-items: center;
		gap: 1.15rem;
		background: rgba(255, 255, 255, 0.92);
		backdrop-filter: blur(14px);
		border: 1px solid #d1d9e6;
		border-radius: 9999px;
		padding: 0.6rem 1.4rem;
		box-shadow: 0 10px 30px -8px rgba(15, 23, 42, 0.12);
		z-index: 40;
	}

	.dock-btn {
		background: none;
		border: none;
		font-size: 0.9rem;
		font-weight: 500;
		color: #475569;
		cursor: pointer;
		padding: 0.3rem 0.5rem;
		transition: color 0.15s;
	}

	.dock-btn:hover {
		color: #0f172a;
	}

	.dots {
		display: flex;
		gap: 0.45rem;
		max-width: 260px;
		overflow-x: auto;
		scrollbar-width: none;
	}

	.dots::-webkit-scrollbar {
		display: none;
	}

	.dot {
		width: 9px;
		height: 9px;
		border-radius: 50%;
		background: #cbd5e1;
		border: none;
		cursor: pointer;
		flex-shrink: 0;
		transition: all 0.2s;
	}

	.dot.active {
		background: #0f172a;
		transform: scale(1.3);
	}

	.counter {
		font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
		font-size: 0.85rem;
		color: #64748b;
		min-width: 3.6rem;
		text-align: center;
	}

	/* ========== MODALS ========== */
	.modal-backdrop {
		position: fixed;
		inset: 0;
		background: rgba(15, 23, 42, 0.45);
		backdrop-filter: blur(5px);
		display: flex;
		align-items: center;
		justify-content: center;
		z-index: 50;
		padding: 1.5rem;
	}

	.modal {
		background: white;
		border-radius: 1.15rem;
		border: 1px solid #e2e8f0;
		width: 100%;
		max-width: 640px;
		max-height: 78vh;
		overflow: hidden;
		box-shadow: 0 30px 60px -15px rgba(0, 0, 0, 0.18);
	}

	.modal.small {
		max-width: 360px;
		padding: 1.75rem;
	}

	.modal-header {
		display: flex;
		justify-content: space-between;
		align-items: center;
		padding: 1.15rem 1.5rem;
		border-bottom: 1px solid #f1f5f9;
	}

	.modal-header h3 {
		margin: 0;
		font-size: 1.05rem;
	}

	.modal-header button {
		background: none;
		border: none;
		font-size: 1.5rem;
		color: #94a3b8;
		cursor: pointer;
		line-height: 1;
	}

	.modal-body {
		padding: 0.9rem;
		overflow-y: auto;
		max-height: 62vh;
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 0.5rem;
	}

	@media (max-width: 600px) {
		.modal-body {
			grid-template-columns: 1fr;
		}
	}

	.toc-item {
		display: flex;
		align-items: center;
		gap: 0.7rem;
		padding: 0.8rem 1rem;
		border-radius: 0.6rem;
		border: 1px solid transparent;
		background: none;
		text-align: left;
		cursor: pointer;
		font-size: 0.95rem;
		color: #334155;
		transition: all 0.15s;
	}

	.toc-item:hover {
		background: #f8fafc;
		border-color: #e2e8f0;
	}

	.toc-item.current {
		background: #f1f5f9;
		font-weight: 600;
		color: #0f172a;
	}

	.toc-item .num {
		font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
		font-size: 0.85rem;
		color: #64748b;
	}

	.modal.small ul {
		list-style: none;
		padding: 0;
		margin: 1.15rem 0;
		font-size: 0.95rem;
		color: #334155;
	}

	.modal.small li {
		margin-bottom: 0.6rem;
	}

	.close-btn {
		width: 100%;
		padding: 0.7rem;
		background: #0f172a;
		color: white;
		border: none;
		border-radius: 0.6rem;
		font-size: 0.95rem;
		font-weight: 500;
		cursor: pointer;
		transition: background 0.15s;
	}

	.close-btn:hover {
		background: #1e293b;
	}
</style>
