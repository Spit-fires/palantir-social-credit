<script lang="ts">
    import Logo from '$lib/components/logo.svelte';
    import line from '$lib/assets/line.svg';
    import { page } from '$app/stores';

    // let name = "Jeffrey Epstein"
    // let goyim_id = "G-432-683"
    // let score = 1000000
    let name = $page.url.searchParams.get('name');
    let goyim_id = $page.url.searchParams.get('goyim_id');
    let score = Number($page.url.searchParams.get('score'));

    let score_p = score - 100000
    let scorePercentage = 100 - (score_p / 900000) * 100
    
    // generate a random zone access with 2 letters and 2 numbers
    function generateZoneAccess(): string {
        const letters = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ';
        const numbers = '123456789';
        
        const letter1 = letters[Math.floor(Math.random() * letters.length)];
        const number1 = numbers[Math.floor(Math.random() * numbers.length)];
        const letter2 = letters[Math.floor(Math.random() * letters.length)];
        const number2 = numbers[Math.floor(Math.random() * numbers.length)];
        
        return `${letter1}${number1}-${letter2}${number2}`;
    }
    
    let zone_access = generateZoneAccess();

    let kosher_tier: string

    // Select kosher tier based on how much score.
    if (score == 100000) {
        kosher_tier = "Khamas"
    }
    else if (score > 100000 && score < 200000) {
        kosher_tier = "Terrible Goy"
    }
    else if (score >= 200000 && score < 400000) {
        kosher_tier = "Bad Goy"
    }
    else if (score >= 400000 && score < 600000) {
        kosher_tier = "Okay Goy"
    }
    else if (score >= 600000 && score < 800000) {
        kosher_tier = "Good Goy"
    }
    else if (score >= 800000 && score < 1000000) {
        kosher_tier = "Perfect Goy"
    }
    else if (score == 1000000) {
        kosher_tier = "Supreme Goy"
    }
    
    

    const scaleMarkers = [
        {
        label: "F",
        class: "flex flex-col w-px items-center relative mb-[-17.00px]",
        },
        {
        label: "c",
        class: "flex flex-col w-px items-center relative mb-[-17.00px]",
        },
        {
        label: "b",
        class: "flex flex-col w-px items-center relative mb-[-17.00px]",
        },
        {
        label: "a",
        class: "flex flex-col w-px items-center relative mb-[-17.00px]",
        },
        {
        label: "s",
        class:
            "flex flex-col w-px items-center relative mb-[-17.00px] mr-[-1.00px]",
        },
    ];
</script>

<div class="flex px-[22px] py-12 flex-col justify-center items-center gap-8 min-h-screen">
    <div class="flex flex-col justify-center items-center gap-4">
        <Logo />
        <div class="flex items-center flex-col">
            <h1 class="self-stretch text-center font-medium text-4xl font-['OPTIBankGothic-Light'] text-neutral-200 tracking-[0.72px]">PALANTIR</h1>
            <h1 class="self-stretch text-center font-medium text-4xl font-['OPTIBankGothic'] tracking-[0.72px]">SOCIAL CREDIT</h1>
        </div>
    </div>
    <div class="flex items-center shrink-0 w-[347px] h-[144px]">
        <div class="flex items-center self-stretch w-[173.5px] shrink-0">
            <p class="text-base font-medium tracking-[0.32px] leading-6 font-['OPTIBankGothic-Light'] text-neutral-300">
                NAME :
                <br>
                GOYIM ID :
                <br>
                KOSHER TIER :
                <br>
                ZONE ACCESS :
            </p>
        </div>
        <div class="flex items-center self-stretch w-[173.5px] shrink-0 justify-end">
            <p class="text-base font-medium tracking-[0.32px] leading-6 font-['OPTIBankGothic-Light'] text-neutral-300">
                {name}
                <br>
                G-{goyim_id ? `${goyim_id.slice(0, Math.ceil(goyim_id.length / 2))}-${goyim_id.slice(Math.ceil(goyim_id.length / 2))}` : ''}
                <br>
                {kosher_tier}
                <br>
                {zone_access}
            </p>
        </div>
    </div>
    <div class="flex shrink-0 w-[347px] h-[84px] bg-transparent border-none pb-12 items-start flex-col">
        <div class="p-0 flex flex-col">
            <div class="flex w-[347px] h-16 relative items-center justify-end border border-solid border-neutral-500 bg-[linear-gradient(90deg,rgba(193,0,7,1)_0%,rgba(179,20,26,1)_40%,rgba(255,105,0,1)_60%,rgba(255,223,32,1)_70%,rgba(154,230,0,1)_80%,rgba(94,165,0,1)_100%)]">
                <div class="relative self-stretch bg-neutral-950 border-t [border-top-style:solid] border-r [border-right-style:solid] border-b [border-bottom-style:solid] border-neutral-500" style="width: {scorePercentage}%"></div>
            </div>

            <div class="flex w-[347px] h-1 relative items-start justify-between">
                {#each scaleMarkers as marker, index (index)}
                <div class={marker.class}>
                    <img
                    class="relative w-px h-2.5 object-cover"
                    alt="Line"
                    src={line}
                    />

                    <div class="relative self-stretch ml-[-0.50px] font-['OPTIBankGothic-Light'] font-normal text-neutral-500 text-[8px] text-center tracking-[0] leading-[normal]">
                    {marker.label}
                    </div>
                </div>
                {/each}
            </div>
        </div>
    </div>

    <div class="flex w-[308px] flex-col items-center gap-2.5">
        <h1 class="font-['OPTIBankGothic'] text-center text-5xl font-medium self-stretch">{score.toLocaleString('en-US')}</h1>
        <h1 class="font-['OPTIBankGothic-Light'] text-center text-xl font-medium text-neutral-300 self-stretch">CREDIT SCORE</h1>
    </div>
    {#if score >= 600000 && score < 1000000}
    <div class="flex min-w-[222px] w-fit p-4 h-12 justify-center items-center gap-2.5 shrink-0 rounded-3xl from-0% from-lime-600 via-50% via-lime-400 to-100% to-lime-600 bg-gradient-to-r">
        <h1 class="font-['OPTIBankGothic'] text-background text-center stroke-[1px] stroke-background text-2xl font-medium tracking-[0.96px]">{kosher_tier}</h1>
    </div>
    {:else if score < 600000 && score >= 400000}
    <div class="flex min-w-[222px] w-fit p-4 h-12 justify-center items-center gap-2.5 shrink-0 rounded-3xl from-0% from-yellow-600 via-50% via-yellow-400 to-100% to-yellow-600 bg-gradient-to-r">
        <h1 class="font-['OPTIBankGothic'] text-background text-center stroke-[1px] stroke-background text-2xl font-medium tracking-[0.96px]">{kosher_tier}</h1>
    </div>
    {:else if score == 1000000}
    <div class="flex min-w-[222px] w-fit p-4 h-12 justify-center items-center gap-2.5 shrink-0 rounded-3xl from-0% from-blue-600 via-50% via-blue-400 to-100% to-blue-600 bg-gradient-to-r">
        <h1 class="font-['OPTIBankGothic'] text-background text-center stroke-[1px] stroke-background text-2xl font-medium tracking-[0.96px]">{kosher_tier}</h1>
    </div>
    {:else}
    <div class="flex min-w-[222px] w-fit p-4 h-12 justify-center items-center gap-2.5 shrink-0 rounded-3xl from-0% from-red-600 via-50% via-red-400 to-100% to-red-600 bg-gradient-to-r">
        <h1 class="font-['OPTIBankGothic'] text-background text-center stroke-[1px] stroke-background text-2xl font-medium tracking-[0.96px]">{kosher_tier}</h1>
    </div>
    {/if}
</div>