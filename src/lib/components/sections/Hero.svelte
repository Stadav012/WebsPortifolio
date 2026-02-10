<script lang="ts">
  import Blob from '$lib/components/ui/Blob.svelte';
  import { onMount } from 'svelte';
  import { goto } from '$app/navigation';
  
  let tools = ["Three.js", "React", "WebGL", "Tailwind", "Blender", "GSAP"];
  
  let activeBlob: string | null = null;

  async function handleBlobClick(id: string) {
    if (activeBlob) return;
    activeBlob = id;
    
    // Wait for animation to complete (match duration-700)
    setTimeout(() => {
        goto(`/${id}`);
    }, 800);
  }
</script>

<section class="min-h-screen relative flex items-center justify-center p-4 md:p-10 overflow-hidden">
  
  <!-- Central Hero Blob -->
  <div class="relative z-10 max-w-4xl w-full text-center transition-opacity duration-500 {activeBlob ? 'opacity-0 pointer-events-none' : 'opacity-100'}">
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
  
  <!-- "More" - Top Left -->
  <div 
     class="absolute transition-all duration-700 ease-in-out z-20
     {activeBlob === 'more' ? 'fixed inset-0 w-screen h-screen rounded-none top-0 left-0 bg-[var(--surface-blob)] flex items-center justify-center' : 'top-32 left-10 md:left-20 hidden md:block'}
     {activeBlob && activeBlob !== 'more' ? 'opacity-0 scale-0' : 'opacity-100 scale-100'}
     "
     on:click={() => handleBlobClick('more')}
     on:keydown={(e) => e.key === 'Enter' && handleBlobClick('more')}
     role="button"
     tabindex="0"
  >
    <Blob 
      radius={activeBlob === 'more' ? '0' : '50px'} 
      className="px-8 py-4 !flex-row items-center gap-4 w-64 hover:bg-[var(--surface-hover)] transition-colors cursor-pointer group {activeBlob === 'more' ? '!w-full !h-full !rounded-none justify-center' : ''}"
    >
      <div class="w-10 h-10 rounded-full bg-white/5 flex items-center justify-center group-hover:bg-[var(--accent-cyan)] group-hover:text-[var(--bg-deep)] transition-colors {activeBlob === 'more' ? 'scale-150' : ''}">
        <span class="text-xl">ME</span>
      </div>
      <div class="flex flex-col {activeBlob === 'more' ? 'items-center' : ''}">
        <span class="font-medium text-lg {activeBlob === 'more' ? 'text-4xl' : ''}">More</span>
        <span class="text-xs text-[var(--text-muted)] {activeBlob === 'more' ? 'hidden' : ''}">About & Contact</span>
      </div>
    </Blob>
  </div>
  
  <!-- "Toolbox" - Left Side -->
  <div 
    class="absolute transition-all duration-700 ease-in-out z-20
    {activeBlob === 'toolbox' ? 'fixed inset-0 w-screen h-screen rounded-none top-0 left-0 bg-[var(--surface-blob)] flex items-center justify-center' : 'bottom-20 left-4 md:left-16 hidden md:block w-64'}
    {activeBlob && activeBlob !== 'toolbox' ? 'opacity-0 scale-0' : 'opacity-100 scale-100'}
    "
    on:click={() => handleBlobClick('toolbox')} 
    on:keydown={(e) => e.key === 'Enter' && handleBlobClick('toolbox')}
    role="button"
    tabindex="0"
  >
    <Blob 
        radius={activeBlob === 'toolbox' ? '0' : '40% 60% 70% 30% / 50% 60% 30% 60%'} 
        className="p-8 cursor-pointer hover:bg-[var(--surface-hover)] transition-colors {activeBlob === 'toolbox' ? '!w-full !h-full !rounded-none flex flex-col items-center justify-center' : ''}"
    >
      <h3 class="text-[var(--accent-cyan)] mb-6 font-medium {activeBlob === 'toolbox' ? 'text-6xl mb-10' : ''}">Toolbox</h3>
      <div class="flex flex-wrap gap-2 {activeBlob === 'toolbox' ? 'justify-center max-w-2xl gap-4' : ''}">
        {#each tools as tool}
          <span class="glass px-3 py-1 rounded-full text-xs border border-white/5 hover:border-[var(--accent-cyan)]/50 transition-colors cursor-default {activeBlob === 'toolbox' ? 'text-xl px-6 py-3' : ''}">
            {tool}
          </span>
        {/each}
      </div>
    </Blob>
  </div>

  <!-- "Projects" - Top Right -->
  <div 
     class="absolute transition-all duration-700 ease-in-out z-20
     {activeBlob === 'projects' ? 'fixed inset-0 w-screen h-screen rounded-none top-0 left-0 bg-[var(--bg-deep)]' : 'top-24 right-4 md:right-16 hidden md:block w-72'}
     {activeBlob && activeBlob !== 'projects' ? 'opacity-0 scale-0' : 'opacity-100 scale-100'}
     "
     on:click={() => handleBlobClick('projects')}
     on:keydown={(e) => e.key === 'Enter' && handleBlobClick('projects')}
     role="button"
     tabindex="0"
  >
    <Blob 
        radius={activeBlob === 'projects' ? '0' : '60% 40% 30% 70% / 60% 30% 70% 40%'} 
        className="p-0 overflow-hidden group h-72 relative cursor-pointer {activeBlob === 'projects' ? '!w-full !h-full !rounded-none' : ''}"
    >
       <!-- Placeholder for Project Image -->
       <div class="absolute inset-0 bg-gradient-to-br from-indigo-900/40 to-[var(--bg-deep)] opacity-80 group-hover:scale-110 transition-transform duration-700 {activeBlob === 'projects' ? 'opacity-100 scale-110' : ''}"></div>
       <div class="absolute inset-0 flex flex-col items-center justify-center p-6 text-center">
         <div class="w-16 h-16 rounded-full border border-[var(--accent-cyan)]/30 mb-4 flex items-center justify-center transition-all duration-500 {activeBlob === 'projects' ? 'scale-150 mb-8' : ''}">
            <span class="text-2xl">⚡</span>
         </div>
         <h3 class="text-2xl font-bold transition-all duration-500 {activeBlob === 'projects' ? 'text-6xl' : ''}">Projects</h3>
         <p class="text-sm text-[var(--text-muted)] mt-2 {activeBlob === 'projects' ? 'text-xl mt-4' : ''}">Explore my recent work</p>
       </div>
       
       <div class="absolute top-4 right-4 transition-opacity {activeBlob === 'projects' ? 'opacity-0' : ''}">
         <div class="w-8 h-8 rounded-full bg-white/10 flex items-center justify-center group-hover:bg-[var(--accent-cyan)] group-hover:text-[var(--bg-deep)] transition-colors">↗</div>
       </div>
    </Blob>
  </div>

  <!-- "Hobbies" - Bottom Right -->
   <div 
      class="absolute transition-all duration-700 ease-in-out z-20
      {activeBlob === 'hobbies' ? 'fixed inset-0 w-screen h-screen rounded-none top-0 left-0 bg-[var(--bg-deep)]' : 'bottom-16 right-10 md:right-24 hidden md:block w-64'}
      {activeBlob && activeBlob !== 'hobbies' ? 'opacity-0 scale-0' : 'opacity-100 scale-100'}
      "
      on:click={() => handleBlobClick('hobbies')}
      on:keydown={(e) => e.key === 'Enter' && handleBlobClick('hobbies')}
      role="button"
      tabindex="0"
   >
    <Blob 
        radius={activeBlob === 'hobbies' ? '0' : '30% 70% 70% 30% / 30% 30% 70% 70%'} 
        className="p-8 h-64 relative overflow-hidden group flex flex-col justify-between cursor-pointer {activeBlob === 'hobbies' ? '!w-full !h-full !rounded-none justify-center items-center' : ''}"
    >
      <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-transparent to-transparent z-10 {activeBlob === 'hobbies' ? 'opacity-90' : ''}"></div>
      
      <div class="relative z-20 transition-all duration-500 {activeBlob === 'hobbies' ? 'scale-150 mb-8' : ''}">
        <h3 class="text-[var(--accent-cyan)] font-medium {activeBlob === 'hobbies' ? 'text-4xl' : ''}">Hobbies</h3>
      </div>

      <div class="relative z-20 grid grid-cols-2 gap-2 mt-4 {activeBlob === 'hobbies' ? 'gap-8 mt-10' : ''}">
         <span class="text-xs text-[var(--text-muted)] {activeBlob === 'hobbies' ? 'text-xl' : ''}">• Gaming</span>
         <span class="text-xs text-[var(--text-muted)] {activeBlob === 'hobbies' ? 'text-xl' : ''}">• Sci-Fi</span>
         <span class="text-xs text-[var(--text-muted)] {activeBlob === 'hobbies' ? 'text-xl' : ''}">• AI Art</span>
         <span class="text-xs text-[var(--text-muted)] {activeBlob === 'hobbies' ? 'text-xl' : ''}">• Synth</span>
      </div>

       <div class="absolute bottom-[-20px] right-[-20px] opacity-20 group-hover:opacity-40 transition-opacity rotate-12 {activeBlob === 'hobbies' ? 'scale-150 opacity-10' : ''}">
          <span class="text-9xl">🎮</span>
       </div>
    </Blob>
  </div>

</section>
