<script lang="ts">
  import Blob from '$lib/components/ui/Blob.svelte';
  import { onMount, tick } from 'svelte';
  import { goto } from '$app/navigation';

  let tools = ["Three.js", "React", "WebGL", "Tailwind", "Blender", "GSAP"];
  
  let isNavigating = false;
  
  // Portal State
  let portalStyle = "";
  let portalVisible = false;
  let portalContent = ""; // To optionally carry content over, mainly background color
  let activeId = "";

  async function handleBlobClick(e: MouseEvent, id: string, colorClass: string) {
    if (isNavigating) return;
    isNavigating = true;
    activeId = id;
    
    // 1. Measure the clicked element
    const target = (e.currentTarget as HTMLElement).querySelector('.blob-container') as HTMLElement;
    const rect = target.getBoundingClientRect();
    
    // 2. Set initial portal state to match the blob exactly
    // We use formatted css string for the style
    portalStyle = `
        top: ${rect.top}px;
        left: ${rect.left}px;
        width: ${rect.width}px;
        height: ${rect.height}px;
        border-radius: ${getComputedStyle(target).borderRadius};
        background-color: ${getComputedStyle(target).backgroundColor};
        background-image: ${getComputedStyle(target).backgroundImage};
    `;
    portalVisible = true;
    
    // 3. Force reflow/tick to ensure initial state is rendered
    await tick();

    // 4. Animate to full screen
    // We utilize a slight delay to allow the browser to register the initial Frame
    setTimeout(() => {
        portalStyle = `
            top: 0px;
            left: 0px;
            width: 100vw;
            height: 100vh;
            border-radius: 0px;
            background-color: ${getComputedStyle(target).backgroundColor};
            background-image: ${getComputedStyle(target).backgroundImage};
        `;
    }, 20);

    // 5. Navigate after animation
    setTimeout(() => {
        goto(`/${id}`);
    }, 800);
  }
</script>

<section class="min-h-screen relative flex items-center justify-center p-4 md:p-10 overflow-hidden">
  
  <!-- Portal Overlay (The smooth transition layer) -->
  {#if portalVisible}
      <div 
        class="fixed z-50 transition-all duration-700 ease-[cubic-bezier(0.87,0,0.13,1)] pointer-events-none"
        style="{portalStyle}"
      ></div>
  {/if}

  <!-- Central Hero Blob -->
  <div class="relative z-10 max-w-4xl w-full text-center transition-opacity duration-300 {isNavigating ? 'opacity-0 scale-95' : 'opacity-100'}">
    <Blob className="p-12 md:p-24 relative mx-auto overflow-hidden" radius="var(--radius-blob-2)">
      
      <!-- Background Layer -->
      <div class="absolute inset-0 z-0 bg-cover bg-center" style="background-image: linear-gradient(to bottom, rgba(2, 44, 34, 0.85), rgba(17, 24, 39, 0.9), #000000), url('/images/bg-hero-center.png');"></div>

      <!-- Content -->
      <div class="relative z-10 flex flex-col items-center">
          <div class="mb-6">
            <span class="glass px-5 py-2 rounded-full text-xs font-medium uppercase tracking-widest text-[var(--accent-cyan)] border border-[var(--accent-cyan)]/30 shadow-[0_0_20px_rgba(34,211,238,0.2)]">
              Creative Developer
            </span>
          </div>

          <h1 class="text-6xl md:text-8xl mb-6 leading-tight font-display">
            <span class="block text-white drop-shadow-lg">Digital</span>
            <span class="block bg-gradient-to-r from-[var(--accent-cyan)] via-teal-200 to-[var(--accent-cyan)] bg-clip-text text-transparent bg-[length:200%_auto] animate-gradient">
                Alchemist
            </span>
          </h1>
          
          <p class="text-gray-300 max-w-lg mx-auto text-lg md:text-xl leading-relaxed font-light">
            Crafting organic digital experiences that bridge the gap between human intuition and code.
          </p>

          <div class="mt-10">
             <button class="w-14 h-14 rounded-full bg-[var(--accent-cyan)] text-[var(--bg-deep)] flex items-center justify-center mx-auto hover:scale-110 hover:shadow-[0_0_30px_rgba(34,211,238,0.6)] transition-all duration-300">
               <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 5v14M19 12l-7 7-7-7"/></svg>
             </button>
          </div>
      </div>

    </Blob>
  </div>
  
  <!-- Surrounding Floaters -->
  
  <!-- "More" - Top Left -->
  <div 
     class="absolute top-32 left-10 md:left-20 hidden md:block transition-all duration-500 {isNavigating ? 'opacity-0 scale-50' : ''}"
     on:click={(e) => handleBlobClick(e, 'more', '')}
     on:keydown={(e) => e.key === 'Enter' && handleBlobClick(e as any, 'more', '')}
     role="button"
     tabindex="0"
  >
    <Blob radius="50px" className="px-8 py-4 !flex-row items-center gap-4 w-64 transition-transform hover:scale-105 cursor-pointer group relative overflow-hidden">
      <!-- Background Layer -->
      <div class="absolute inset-0 z-0 bg-cover bg-center" style="background-image: linear-gradient(to bottom right, rgba(22, 78, 99, 0.9), rgba(30, 58, 138, 0.9), #000000), url('/images/bg-more.png');"></div>

      <!-- Content -->
      <div class="relative z-10 flex flex-row items-center gap-4 w-full">
        <div class="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center group-hover:bg-[var(--accent-cyan)] group-hover:text-[var(--bg-deep)] transition-colors">
            <span class="text-xl">ME</span>
        </div>
        <div class="flex flex-col">
            <span class="font-medium text-lg">More</span>
            <span class="text-xs text-[var(--text-muted)]">About & Contact</span>
        </div>
      </div>
    </Blob>
  </div>
  
  <!-- "Toolbox" - Left Side -->
  <div 
    class="absolute bottom-20 left-4 md:left-16 hidden md:block w-64 transition-all duration-500 {isNavigating ? 'opacity-0 scale-50' : ''}"
    on:click={(e) => handleBlobClick(e, 'toolbox', '')} 
    on:keydown={(e) => e.key === 'Enter' && handleBlobClick(e as any, 'toolbox', '')}
    role="button"
    tabindex="0"
  >
    <Blob 
        radius="40% 60% 70% 30% / 50% 60% 30% 60%" 
        className="p-8 cursor-pointer transition-transform hover:scale-105 relative overflow-hidden"
    >
        <!-- Background Layer -->
        <div class="absolute inset-0 z-0 bg-cover bg-center" style="background-image: linear-gradient(to bottom left, rgba(6, 78, 59, 0.9), rgba(19, 78, 74, 0.9), #000000), url('/images/bg-toolbox.png');"></div>
      
        <!-- Content -->
        <div class="relative z-10">
            <h3 class="text-[var(--accent-cyan)] mb-6 font-medium">Toolbox</h3>
            <div class="flex flex-wrap gap-2">
                {#each tools as tool}
                <span class="glass px-3 py-1 rounded-full text-xs border border-white/5 hover:border-[var(--accent-cyan)]/50 transition-colors cursor-default">
                    {tool}
                </span>
                {/each}
            </div>
        </div>
    </Blob>
  </div>

  <!-- "Projects" - Top Right -->
  <div 
     class="absolute top-24 right-4 md:right-16 hidden md:block w-72 transition-all duration-500 {isNavigating ? 'opacity-0 scale-50' : ''}"
     on:click={(e) => handleBlobClick(e, 'projects', '')}
     on:keydown={(e) => e.key === 'Enter' && handleBlobClick(e as any, 'projects', '')}
     role="button"
     tabindex="0"
  >
    <Blob 
        radius="60% 40% 30% 70% / 60% 30% 70% 40%" 
        className="p-0 overflow-hidden group h-72 relative cursor-pointer transition-transform hover:scale-105"
    >
       <!-- Background Layer -->
       <div class="absolute inset-0 z-0 bg-cover bg-center" style="background-image: linear-gradient(to bottom right, rgba(76, 29, 149, 0.85), rgba(49, 46, 129, 0.9), #000000), url('/images/bg-projects.png');"></div>

       <!-- Content -->
       <div class="absolute inset-0 flex flex-col items-center justify-center p-6 text-center z-10">
         <div class="w-16 h-16 rounded-full border border-[var(--accent-cyan)]/30 mb-4 flex items-center justify-center">
            <span class="text-2xl">⚡</span>
         </div>
         <h3 class="text-2xl font-bold">Projects</h3>
         <p class="text-sm text-[var(--text-muted)] mt-2">Explore my recent work</p>
       </div>
       
       <div class="absolute top-4 right-4 z-10">
         <div class="w-8 h-8 rounded-full bg-white/10 flex items-center justify-center group-hover:bg-[var(--accent-cyan)] group-hover:text-[var(--bg-deep)] transition-colors">↗</div>
       </div>
    </Blob>
  </div>

  <!-- "Hobbies" - Bottom Right -->
   <div 
      class="absolute bottom-16 right-10 md:right-24 hidden md:block w-64 transition-all duration-500 {isNavigating ? 'opacity-0 scale-50' : ''}"
      on:click={(e) => handleBlobClick(e, 'hobbies', '')}
      on:keydown={(e) => e.key === 'Enter' && handleBlobClick(e as any, 'hobbies', '')}
      role="button"
      tabindex="0"
   >
    <Blob 
        radius="30% 70% 70% 30% / 30% 30% 70% 70%" 
        className="p-8 h-64 relative overflow-hidden group flex flex-col justify-between cursor-pointer transition-transform hover:scale-105"
    >
      <!-- Background Layer -->
      <div class="absolute inset-0 z-0 bg-cover bg-center" style="background-image: linear-gradient(to top right, rgba(112, 26, 117, 0.85), rgba(88, 28, 135, 0.9), #000000), url('/images/bg-hobbies.png');"></div>
      
      <div class="relative z-20">
        <h3 class="text-[var(--accent-cyan)] font-medium">Hobbies</h3>
      </div>

      <div class="relative z-20 grid grid-cols-2 gap-2 mt-4">
         <span class="text-xs text-[var(--text-muted)]">• Gaming</span>
         <span class="text-xs text-[var(--text-muted)]">• Sci-Fi</span>
         <span class="text-xs text-[var(--text-muted)]">• AI Art</span>
         <span class="text-xs text-[var(--text-muted)]">• Synth</span>
      </div>

       <div class="absolute bottom-[-20px] right-[-20px] opacity-20 group-hover:opacity-40 transition-opacity rotate-12">
          <span class="text-9xl">🎮</span>
       </div>
    </Blob>
  </div>

</section>
