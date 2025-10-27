<script>
	import '../app.css';
	import BMICalculator from '$lib/BMICalculator.svelte';
	import favicon from '$lib/assets/favicon.svg';
	
	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>
<h2 class="text-3xl font-bold mt-10 mb-6 text-center">Project: BMI Calculator Demo</h2>
<BMICalculator />

{@render children?.()}
