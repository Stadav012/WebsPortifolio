<script lang="ts">
  import Navbar from '$lib/components/layout/Navbar.svelte';
  
  const skillCategories = [
    {
        title: "Core Expertise",
        skills: ["Artificial Intelligence (AI)", "Internet of Things (IoT)", "Software Engineering", "Machine Learning", "Data Analysis", "Generative AI"]
    },
    {
        title: "Languages & Frameworks",
        skills: ["React.js", "Node.js", "Vue.js", "Java", "Python", "SQL / MySQL", "TypeScript"]
    },
    {
        title: "Tools & Libraries",
        skills: ["Vector Databases", "Firebase", "ShadcnUI", "Git", "Google Cloud", "Tailwind CSS"]
    },
    {
        title: "Soft Skills",
        skills: ["Collaborative Problem Solving", "Pitching Ideas", "Leadership", "Communication"]
    }
  ];
</script>

<div 
  class="min-h-screen text-white p-6 md:p-10 pt-32 bg-cover bg-center fixed inset-0 overflow-y-auto" 
  style="background-image: linear-gradient(to bottom left, rgba(6, 78, 59, 0.9), rgba(19, 78, 74, 0.9), #000000), url('/images/bg-toolbox.png');"
>
  <div class="relative z-10 max-w-6xl mx-auto">
    <h1 class="text-6xl font-display mb-12 text-[var(--accent-cyan)]">Toolbox</h1>
    
    <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
        {#each skillCategories as category}
            <div class="glass p-6 rounded-2xl border border-white/5 hover:border-[var(--accent-cyan)]/30 transition-colors h-full">
                <h2 class="text-xl font-display mb-6 text-[var(--accent-cyan)] h-12 flex items-center">{category.title}</h2>
                <ul class="space-y-3">
                    {#each category.skills as skill}
                        <li class="flex items-center gap-3 text-sm text-gray-300">
                            <span class="w-1.5 h-1.5 rounded-full bg-[var(--accent-cyan)]/50"></span>
                            {skill}
                        </li>
                    {/each}
                </ul>
            </div>
        {/each}
    </div>
    
  </div>
</div>
