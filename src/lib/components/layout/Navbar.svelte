<script lang="ts">
  import { page } from '$app/stores';
</script>

<nav class="fixed top-6 right-6 z-50">
  <div class="glass px-6 py-3 rounded-full flex items-center gap-6 text-sm font-medium tracking-wide">
    <a href="#work" class="hover:text-[var(--accent-cyan)] transition-colors">Work</a>
    <a href="#playground" class="hover:text-[var(--accent-cyan)] transition-colors">Playground</a>
    <a 
      href="#contact" 
      class="bg-[var(--accent-cyan)] text-[var(--bg-deep)] px-5 py-2 rounded-full hover:bg-white transition-colors font-semibold"
    >
      Contact
    </a>
  </div>
</nav>

<nav class="fixed top-6 left-6 z-50">
  <div class="glass px-5 py-3 rounded-full font-bold tracking-wider text-[var(--accent-cyan)]">
    AR.
  </div>
</nav>
