<script lang="ts">
  export let radius = "var(--radius-blob-1)";
  export let className = "";
  export let delay = 0;
</script>

<div 
  class="blob-container {className}" 
  style="border-radius: {radius}; animation-delay: {delay}ms;"
>
  <slot />
</div>

<style>
  .blob-container {
    padding: 2rem;
    display: flex;
    flex-direction: column;
    justify-content: center;
    /* Transition is handled in global CSS, but we can override here if needed */
  }
</style>
