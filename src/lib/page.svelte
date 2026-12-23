<script lang="ts">
    let { children, class : className = "", ...rest } = $props();
</script>

<section class={className + " page"}>
    {@render children?.()}
</section>
