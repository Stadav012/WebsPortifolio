<script>
  import Blob from '$lib/components/ui/Blob.svelte';
  
  // Mock data for now
  const tools = ['Three.js', 'React', 'WebGL', 'Tailwind', 'Blender', 'GSAP'];
</script>

<section class="min-h-screen relative flex items-center justify-center p-4 md:p-10 overflow-hidden">
  
  <!-- Central Hero Blob -->
  <div class="relative z-10 max-w-4xl w-full text-center">
    <Blob className="p-12 md:p-24 bg-[var(--surface-blob)] relative mx-auto" radius="var(--radius-blob-2)">
      
      <div class="absolute top-10 left-1/2 -translate-x-1/2">
        <span class="glass px-4 py-1.5 rounded-full text-xs uppercase tracking-widest text-[var(--accent-cyan)] border border-[var(--accent-cyan)]/20">
          Creative Developer
        </span>
      </div>

      <h1 class="text-6xl md:text-8xl mb-4 leading-tight">
        <span class="block">Digital</span>
        <span class="block text-[var(--accent-cyan)]">Alchemist</span>
      </h1>
      
      <p class="text-[var(--text-muted)] max-w-lg mx-auto text-lg md:text-xl leading-relaxed mt-6">
        Crafting organic digital experiences that bridge the gap between human intuition and code.
      </p>

      <div class="mt-10">
         <button class="w-12 h-12 rounded-full bg-[var(--accent-cyan)] text-[var(--bg-deep)] flex items-center justify-center mx-auto hover:scale-110 transition-transform">
           ↓
         </button>
      </div>

    </Blob>
  </div>

  <!-- Surrounding Floaters (Absolute Positioned for now to match strict layout) -->
  
  <!-- "Open to Work" - Top Left -->
  <div class="absolute top-32 left-10 md:left-20 hidden md:block">
    <Blob radius="50px" className="px-8 py-4 !flex-row items-center gap-4 w-64">
      <div class="relative flex h-3 w-3">
        <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-green-400 opacity-75"></span>
        <span class="relative inline-flex rounded-full h-3 w-3 bg-green-500"></span>
      </div>
      <span class="font-medium text-sm">Open to Work</span>
      <span class="ml-auto text-xs text-[var(--text-muted)]">Let's talk</span>
    </Blob>
  </div>

  <!-- "Toolbox" - Left Side -->
  <div class="absolute bottom-20 left-4 md:left-16 hidden md:block w-64">
    <Blob radius="40% 60% 70% 30% / 50% 60% 30% 60%" className="p-8">
      <h3 class="text-[var(--accent-cyan)] mb-6 font-medium">Toolbox</h3>
      <div class="flex flex-wrap gap-2">
        {#each tools as tool}
          <span class="glass px-3 py-1 rounded-full text-xs border border-white/5 hover:border-[var(--accent-cyan)]/50 transition-colors cursor-default">
            {tool}
          </span>
        {/each}
      </div>
    </Blob>
  </div>

  <!-- "Nexus Fin" - Top Right -->
  <div class="absolute top-24 right-4 md:right-16 hidden md:block w-72">
    <Blob radius="60% 40% 30% 70% / 60% 30% 70% 40%" className="p-0 overflow-hidden group h-72 relative">
       <!-- Placeholder for Project Image -->
       <div class="absolute inset-0 bg-gradient-to-br from-blue-900 to-black opacity-80 group-hover:scale-110 transition-transform duration-700"></div>
       <div class="absolute inset-0 flex items-center justify-center">
         <div class="w-32 h-32 rounded-full border border-white/10 flex items-center justify-center">
            <div class="w-20 h-20 rounded-full border border-[var(--accent-cyan)]/30"></div>
         </div>
       </div>
       
       <div class="absolute top-4 right-4">
         <div class="w-8 h-8 rounded-full bg-white/10 flex items-center justify-center">↗</div>
       </div>

       <div class="absolute bottom-6 left-8 z-10">
         <h3 class="text-xl font-bold">Nexus Fin</h3>
         <p class="text-xs text-gray-400 mt-1">● Fintech Dashboard</p>
       </div>
    </Blob>
  </div>

  <!-- "Motion Reel" - Bottom Right -->
   <div class="absolute bottom-16 right-10 md:right-24 hidden md:block w-64">
    <Blob radius="30% 70% 70% 30% / 30% 30% 70% 70%" className="p-0 h-64 relative overflow-hidden group">
      <div class="absolute inset-0 bg-gradient-to-t from-black via-transparent to-transparent z-10"></div>
      <!-- Abstract Image Placeholder -->
      <div class="absolute inset-0 bg-gray-900 group-hover:rotate-3 transition-transform duration-500">
         <div class="w-full h-full bg-[url('https://images.unsplash.com/photo-1550751827-4bd374c3f58b?q=80&w=2670&auto=format&fit=crop')] bg-cover bg-center opacity-60 mix-blend-overlay"></div>
      </div>
      <div class="absolute bottom-6 w-full text-center z-20">
        <h3 class="font-bold">Motion Reel 2024</h3>
      </div>
    </Blob>
  </div>

</section>
