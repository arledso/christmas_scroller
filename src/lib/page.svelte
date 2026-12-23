<script lang="ts">
    let { children, id = "", class : className = "", ...rest } = $props();
</script>

<section class={className + " page"} id={id}>
    {@render children?.()}
</section>
