<script lang="ts">
	import { cn } from "$lib/utils.js";

	let {
		children,
		class: className,
		...restProps
	} = $props();
</script>

<div
	data-slot="input-otp-slot"
	class={cn(
		"border-input aria-invalid:border-destructive dark:bg-input/30 relative flex size-10 items-center justify-center border-y border-r text-sm outline-none transition-all first:rounded-l-md first:border-l last:rounded-r-md",
		className
	)}
	{...restProps}
>
	{@render children?.()}
</div>
