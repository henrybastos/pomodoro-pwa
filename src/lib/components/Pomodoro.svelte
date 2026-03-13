<script lang="ts">
	import { onMount } from 'svelte';

	// Constants
	const WORK_TIME = 25 * 60;
	const BREAK_TIME = 5 * 60;

	// State
	let timeLeft = $state(WORK_TIME);
	let isRunning = $state(false);
	let mode = $state<'Work' | 'Break'>('Work');
	let interval: ReturnType<typeof setInterval> | null = null;

	// Formatted time
	const formattedTime = $derived(() => {
		const minutes = Math.floor(timeLeft / 60);
		const seconds = timeLeft % 60;
		return `${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`;
	});

	function toggleTimer() {
		isRunning = !isRunning;
		if (isRunning) {
			interval = setInterval(() => {
				if (timeLeft > 0) {
					timeLeft -= 1;
				} else {
					stopTimer();
					// Optional: play sound or notify
				}
			}, 1000);
		} else {
			stopTimer();
		}
	}

	function stopTimer() {
		if (interval) clearInterval(interval);
		isRunning = false;
	}

	function setMode(newMode: 'Work' | 'Break') {
		stopTimer();
		mode = newMode;
		timeLeft = newMode === 'Work' ? WORK_TIME : BREAK_TIME;
	}

	function resetTimer() {
		stopTimer();
		timeLeft = mode === 'Work' ? WORK_TIME : BREAK_TIME;
	}

	onMount(() => {
		return () => stopTimer();
	});
</script>

<div class="flex flex-col items-center justify-center min-h-screen p-4 sm:p-6 lg:p-8">
	<!-- Main Card -->
	<div
		class="bg-white rounded-4xl shadow-[0_20px_50px_rgba(0,0,0,0.05)] w-full max-w-[400px] p-10 sm:p-12 transition-all duration-500 hover:shadow-[0_30px_60px_rgba(0,0,0,0.08)]"
	>
		<h1 class="text-3xl font-bold tracking-tight mb-16 text-zinc-900">Pomodoro</h1>

		<div class="flex flex-col items-center gap-2 mb-12">
			<span class="text-zinc-500 font-medium tracking-wide uppercase text-sm">
				{mode}
			</span>
			<div
				class="text-[8rem] font-semibold tabular-nums tracking-tighter leading-none text-zinc-900 select-none cursor-pointer hover:scale-105 transition-transform duration-300"
				onclick={toggleTimer}
				aria-label="Toggle timer"
				role="button"
				tabindex="0"
				onkeydown={(e) => e.key === 'Enter' && toggleTimer()}
			>
				{formattedTime()}
			</div>
			<span class="text-zinc-500 font-medium tracking-wide uppercase text-sm">
				click to start
			</span>
		</div>

		<div class="grid grid-cols-2 gap-4">
			<button
				onclick={() => setMode('Work')}
				class="py-4 px-6 rounded-2xl font-medium transition-all duration-300 {mode === 'Work'
					? 'bg-zinc-900 text-white shadow-lg shadow-zinc-200'
					: 'bg-zinc-100 text-zinc-600 hover:bg-zinc-200'}"
			>
				Work
			</button>
			<button
				onclick={() => setMode('Break')}
				class="py-4 px-6 rounded-2xl font-medium transition-all duration-300 {mode === 'Break'
					? 'bg-zinc-900 text-white shadow-lg shadow-zinc-200'
					: 'bg-zinc-100 text-zinc-600 hover:bg-zinc-200'}"
			>
				Break
			</button>
		</div>

		<div class="mt-8 flex justify-center">
			<button
				onclick={resetTimer}
				class="text-zinc-400 hover:text-zinc-600 text-sm font-medium transition-colors duration-200"
			>
				Reset Timer
			</button>
		</div>
	</div>

	<!-- Instructions / Footer -->
	<p class="mt-8 text-zinc-400 text-sm font-medium">
		Click the time to {isRunning ? 'pause' : 'start'}
	</p>
</div>

<style>
	/* Tabular nums ensure the time doesn't jump as it changes */
	.tabular-nums {
		font-variant-numeric: tabular-nums;
	}
</style>
