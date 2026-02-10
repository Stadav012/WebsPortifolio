<script lang="ts">
  import Navbar from '$lib/components/layout/Navbar.svelte';
  
  const projects = [
    { title: "AfroEat", desc: "Local culinary exploration platform", tags: ["Web", "Local"] },
    { title: "EduTecX", desc: "Co-founded educational technology solution", tags: ["EdTech", "Startup"] },
    { title: "Smart Weather System", desc: "IoT monitoring for weather conditions", tags: ["IoT", "Hardware"] },
    { title: "UniWebs", desc: "University web platform", tags: ["Web", "Academic"] },
    { title: "Counterfeit Drug Detection", desc: "AI-based verification system", tags: ["AI", "HealthTech"] },
    { title: "Song Popularity Predictor", desc: "Data analysis model", tags: ["ML", "Data Science"] }
  ];

  const experience = [
    { 
        role: "Organiser", 
        company: "Google Developer Group on Campus", 
        period: "Sep 2024 – Present",
        desc: "Leading campus developer application and events."
    },
    { 
        role: "Co-founder & Software Engineer", 
        company: "EduTecX", 
        period: "Mar 2024 – Present",
        desc: "Building educational technology solutions in Accra, Ghana."
    },
    { 
        role: "Software Engineer Intern", 
        company: "Maptech Logistics Limited", 
        period: "Jul 2023 – Aug 2023",
        desc: "Developed a GIS-based inventory tracking app using Vue.js."
    },
    { 
        role: "Intern", 
        company: "diiVe", 
        period: "May 2023 – Jul 2023",
        desc: "Led a team developing AI-driven solutions for Vantage Health Technologies using GPT models."
    }
  ];
</script>

<div 
  class="min-h-screen text-white p-6 md:p-10 pt-32 bg-cover bg-center fixed inset-0 overflow-y-auto" 
  style="background-image: linear-gradient(to bottom right, rgba(76, 29, 149, 0.85), rgba(49, 46, 129, 0.9), #000000), url('/images/bg-projects.png');"
>
  <div class="relative z-10 max-w-6xl mx-auto pb-20">
    <h1 class="text-6xl font-display mb-12 text-[var(--accent-cyan)]">Projects & Experience</h1>
    
    <!-- Experience Section -->
    <section class="mb-20">
        <h2 class="text-3xl font-display mb-8 flex items-center gap-4">
            <span class="text-[var(--accent-cyan)]">01.</span> Experience
        </h2>
        <div class="grid md:grid-cols-2 gap-6">
            {#each experience as exp}
                <div class="glass p-6 rounded-2xl border border-white/5 hover:border-[var(--accent-cyan)]/40 transition-colors group">
                    <div class="flex justify-between items-start mb-2">
                        <h3 class="text-xl font-bold group-hover:text-[var(--accent-cyan)] transition-colors">{exp.role}</h3>
                        <span class="text-xs text-[var(--text-muted)] bg-white/5 px-2 py-1 rounded-full">{exp.period}</span>
                    </div>
                    <h4 class="text-lg text-white/80 mb-4">{exp.company}</h4>
                    <p class="text-sm text-[var(--text-muted)] leading-relaxed">{exp.desc}</p>
                </div>
            {/each}
        </div>
    </section>

    <!-- Projects Section -->
    <section>
        <h2 class="text-3xl font-display mb-8 flex items-center gap-4">
            <span class="text-[var(--accent-cyan)]">02.</span> Selected Works
        </h2>
        <div class="grid md:grid-cols-3 gap-6">
            {#each projects as project}
                <div class="group relative aspect-video glass rounded-2xl overflow-hidden border border-white/5 hover:shadow-[0_0_30px_rgba(76,29,149,0.5)] transition-all duration-500">
                    <div class="absolute inset-0 bg-gradient-to-t from-black/90 via-black/20 to-transparent z-10 transition-opacity opacity-80 group-hover:opacity-100"></div>
                    
                    <div class="absolute bottom-0 left-0 p-6 z-20 w-full transform translate-y-2 group-hover:translate-y-0 transition-transform duration-300">
                        <h3 class="text-xl font-bold mb-2 group-hover:text-[var(--accent-cyan)] transition-colors">{project.title}</h3>
                        <p class="text-sm text-gray-300 mb-4 opacity-0 group-hover:opacity-100 transition-opacity duration-300 delay-100">{project.desc}</p>
                        <div class="flex flex-wrap gap-2">
                            {#each project.tags as tag}
                                <span class="text-[10px] uppercase tracking-wider bg-[var(--accent-cyan)]/20 text-[var(--accent-cyan)] px-2 py-1 rounded-md">{tag}</span>
                            {/each}
                        </div>
                    </div>
                </div>
            {/each}
        </div>
    </section>

  </div>
</div>
