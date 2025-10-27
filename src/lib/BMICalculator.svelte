<script>
    // 💡 Step 1b: Variables declare karein (Svelte 5 $state() syntax)
    let weight = $state(0); // Weight in kg
    let height = $state(0); // Height in cm
    let bmiResult = $state(null);
    let status = $state('');
    let bgColor = $state('bg-gray-100');

    // 💡 Step 5a: Reset function
    function resetFields() {
        weight = 0;
        height = 0;
        bmiResult = null;
        status = '';
        bgColor = 'bg-gray-100';
    }



// 💡 Step 3a: Core BMI Calculation Logic (Reactive)
// Jab bhi weight ya height change hoga, yeh block chalega.
$effect(() => {
    // Height ko cm se meters mein convert karein
    const heightInMeters = height / 100;

    if (weight > 0 && heightInMeters > 0) {
        // Step 3b: Formula use karein
        const bmi = weight / (heightInMeters * heightInMeters);
        
        // Result ko do decimal places tak theek karein
        bmiResult = parseFloat(bmi.toFixed(2));
        
        // 💡 Step 4a: Status Classification
        if (bmi < 18.5) {
            status = 'Underweight';
            bgColor = 'bg-yellow-100 border-yellow-500';
        } else if (bmi >= 18.5 && bmi < 24.9) {
            status = 'Healthy Weight';
            bgColor = 'bg-green-100 border-green-500';
        } else if (bmi >= 25 && bmi < 29.9) {
            status = 'Overweight';
            bgColor = 'bg-orange-100 border-orange-500';
        } else {
            status = 'Obese';
            bgColor = 'bg-red-100 border-red-500';
        }
    } else {
        bmiResult = null;
        status = '';
        bgColor = 'bg-gray-100';
    }
});

</script>

<div class="max-w-md mx-auto p-6 bg-white shadow-xl rounded-xl border border-gray-200">
    <h1 class="text-3xl font-bold text-indigo-700 mb-6 border-b pb-2">BMI Calculator</h1>

    <div class="space-y-6">
        <div class="flex space-x-4">
            <div class="flex-1">
                <label for="weight" class="block text-sm font-medium text-gray-700">Weight (kg)</label>
                <input 
                    type="number" 
                    id="weight" 
                    class="mt-1 block w-full border border-gray-300 p-3 rounded-md shadow-sm focus:ring-indigo-500 focus:border-indigo-500" 
                    bind:value={weight} 
                    min="0"
                />
            </div>

            <div class="flex-1">
                <label for="height" class="block text-sm font-medium text-gray-700">Height (cm)</label>
                <input 
                    type="number" 
                    id="height" 
                    class="mt-1 block w-full border border-gray-300 p-3 rounded-md shadow-sm focus:ring-indigo-500 focus:border-indigo-500" 
                    bind:value={height} 
                    min="0"
                />
            </div>
        </div>

        <button 
            on:click={resetFields} 
            class="w-full py-2 px-4 border border-transparent rounded-md shadow-sm text-sm font-medium text-white bg-red-500 hover:bg-red-600 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-red-500 transition"
        >
            Reset Fields
        </button>
    </div>
    
    <!-- {#if bmiResult}
        <div class="mt-8 p-6 text-center rounded-xl shadow-lg border-2 {bgColor} transition-colors duration-500">
            </div>
    {/if} -->
    {#if bmiResult}
        <div class="mt-8 p-6 text-center rounded-xl shadow-lg border-2 {bgColor} transition-colors duration-500">
            <p class="text-xl font-medium text-gray-700 mb-2">Your BMI Score is:</p>
            <p class="text-6xl font-extrabold text-gray-900">{bmiResult}</p>
            <p class="text-2xl font-semibold mt-3" class:text-green-700={status.includes('Healthy')} class:text-red-700={status.includes('Obese')} class:text-orange-700={status.includes('Overweight')} class:text-yellow-700={status.includes('Underweight')}>
                Status: {status}
            </p>
        </div>
    {/if}
</div>