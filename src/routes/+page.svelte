<script lang="ts">
    import * as InputOTP from "$lib/components/ui/input-otp";
    import { Input } from "$lib/components/ui/input";
    import { Label } from "$lib/components/ui/label";
    import { Button } from "$lib/components/ui/button"

    import Logo from '$lib/components/logo.svelte';
</script>

<div class="flex px-[22px] py-12 flex-col justify-center items-center gap-8 min-h-screen">
    <div class="flex flex-col justify-center items-center gap-4">
        <Logo />
        <div class="flex items-center flex-col">
            <h1 class="self-stretch text-center font-medium text-4xl font-['OPTIBankGothic-Light'] text-neutral-200 tracking-[0.72px]">PALANTIR</h1>
            <h1 class="self-stretch text-center font-medium text-4xl font-['OPTIBankGothic'] tracking-[0.72px]">SOCIAL CREDIT</h1>
        </div>
    </div>
    <form class="max-width-[308px]" action="/score" method="GET">
        <div class="flex flex-col gap-2 w-[308px]">
            <Label class="font-['OPTIBankGothic'] text-lg" for="name">Name</Label>
            <Input id="name" type="text" placeholder="Enter your name" class="font-['OPTIBankGothic-light']" name="name" required/>
        </div>
        <div class="flex flex-col gap-2 w-[308px] mt-2">
            <Label class="font-['OPTIBankGothic'] text-lg" for="goyim_id">Goyim ID</Label>
            <div class="font-['OPTIBankGothic-Light'] w-[308px] flex flex-row items-center">
                <InputOTP.Hollow char="G"/>
                <InputOTP.Separator />
                <Input id="goyim_id" type="number" placeholder="Enter 6 digit ID" class="font-['OPTIBankGothic-Light']" pattern="^\d{6}$" name="goyim_id" required />
            </div>
        </div>
        <div class="flex flex-col gap-2 w-[308px] mt-2">
            <Label class="font-['OPTIBankGothic'] text-lg" for="score">Credit Score</Label>
            <Input id="score" type="number" placeholder="Enter credit score" class="font-['OPTIBankGothic-light']" pattern="[0-9]{7}" min=100000 max=1000000 name="score" required />
        </div>
        <div class="flex flex-col gap-2 w-[308px] mt-6">
            <Button class="font-['OPTIBankGothic-Light'] text-2xl" type="submit">Submit</Button>
        </div>
    </form>
    <footer class="font-['OPTIBankGothic'] text-lg mt-auto border-t-2 ">
        Developed by Fahad Hossain
    </footer>
</div>