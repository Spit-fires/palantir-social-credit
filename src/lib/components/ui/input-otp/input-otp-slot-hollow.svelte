<script lang="ts">
  import * as InputOTP from "$lib/components/ui/input-otp/index.js";

  let {
		ref = $bindable(null),
		char,
		...restProps
	} = $props();
</script>

<InputOTP.Root maxlength={1} value={char}>
  {#snippet children({ cells })}
    <InputOTP.Group>
      {#each cells.slice(0, 1) as cell}
        <InputOTP.Slot {cell} />
      {/each}
    </InputOTP.Group>
  {/snippet}
</InputOTP.Root>