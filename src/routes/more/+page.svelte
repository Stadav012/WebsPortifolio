<script>
  import Navbar from '$lib/components/layout/Navbar.svelte';
</script>

<div 
  class="min-h-screen text-white p-6 md:p-10 pt-32 bg-cover bg-center fixed inset-0 overflow-y-auto" 
  style="background-image: linear-gradient(to bottom right, rgba(22, 78, 99, 0.9), rgba(30, 58, 138, 0.9), #000000), url('/images/bg-more.png');"
>
  <div class="relative z-10 max-w-4xl mx-auto">
    <h1 class="text-6xl font-display mb-12 text-[var(--accent-cyan)]">More About Me</h1>
    
    <div class="grid md:grid-cols-2 gap-8">
        <!-- Bio Section -->
        <div class="glass p-8 rounded-3xl border border-white/10">
            <h2 class="text-2xl font-display mb-4 text-[var(--accent-cyan)]">Bio</h2>
            <p class="text-lg leading-relaxed text-gray-200">
                A Computer Science student at Ashesi University and exchange student at UC Berkeley (SCET). I am deeply passionate about Artificial Intelligence (AI) and the Internet of Things (IoT), focusing on their applications in healthcare, agriculture, and smart cities. 
                <br><br>
                With a strong foundation in software engineering and machine learning, I am actively working on projects like BCee and EduTecX to solve real-world problems.
            </p>
        </div>

        <!-- Education Section -->
        <div class="glass p-8 rounded-3xl border border-white/10">
            <h2 class="text-2xl font-display mb-4 text-[var(--accent-cyan)]">Education</h2>
            
            <div class="space-y-6">
                <!-- UC Berkeley -->
                <div class="relative pl-6 border-l-2 border-[var(--accent-cyan)]/30">
                    <div class="absolute -left-[9px] top-0 w-4 h-4 rounded-full bg-[var(--accent-cyan)] shadow-[0_0_10px_var(--accent-cyan)]"></div>
                    <h3 class="text-xl font-medium">University of California, Berkeley</h3>
                    <p class="text-sm text-[var(--text-muted)]">SCET Exchange Student • Jan 2025 – May 2025</p>
                    <p class="text-sm mt-1">Computer Science and Business</p>
                </div>

                <!-- Ashesi -->
                <div class="relative pl-6 border-l-2 border-[var(--accent-cyan)]/30">
                    <div class="absolute -left-[9px] top-0 w-4 h-4 rounded-full bg-[var(--bg-deep)] border border-[var(--accent-cyan)]"></div>
                    <h3 class="text-xl font-medium">Ashesi University</h3>
                    <p class="text-sm text-[var(--text-muted)]">Sep 2022 – Dec 2026</p>
                    <p class="text-sm mt-1">Bachelor of Applied Science (BASc), Computer Science</p>
                </div>
            </div>
        </div>
    </div>
    
  </div>
</div>
