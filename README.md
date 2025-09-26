<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ali Salman - Motion Graphic Designer</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;700;800&display=swap" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=Tomorrow:wght@400;500;700&display=swap" rel="stylesheet">
    <!-- Chosen Palette: Rive-Inspired Palette (Background: #14171A, Primary Accent: #4891FE, Secondary Accent: #FF0080, Text/Icons: #F5F5F5) -->
    <!-- Application Structure Plan: The SPA is designed as an interactive narrative of a professional journey. It starts with a strong hero section for immediate impact. It adds new Gemini-powered features to enhance user engagement. The core is an interactive vertical timeline where users click on a role to see detailed information, encouraging exploration over passive reading. This is followed by a skills visualization section with a dynamic chart and categorized lists to quickly convey technical abilities. Finally, a featured projects section highlights key achievements. This structure guides the user from a broad overview to specific details in a logical, engaging flow, making it more effective than a traditional linear CV. -->
    <!-- Visualization & Content Choices: 
        - Career Journey -> Goal: Organize & Explore -> Presentation: Interactive vertical timeline (HTML/Tailwind) updating a detail pane -> Interaction: Click-to-reveal details -> Justification: Encourages user engagement and prevents information overload.
        - Technical Skills -> Goal: Inform & Compare -> Presentation: Horizontal bar chart (Chart.js) for software proficiency and icon-based list for platforms -> Interaction: Visual comparison of skill levels -> Justification: Provides a quick, scannable, and quantitative view of technical abilities.
        - Key Projects -> Goal: Inform & Impress -> Presentation: Highlight cards (HTML/Tailwind) -> Interaction: Static display with external links -> Justification: Draws attention to high-impact work.
        - Textual Content -> Goal: Inform -> Presentation: Dynamically updated text blocks via JS -> Justification: Delivers context-specific information based on user interaction.
    -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
    <style>
        body {
            font-family: 'Poppins', sans-serif;
            background: #1A1A1A;
            color: #F5F5F5;
            position: relative;
            overflow-x: hidden;
            z-index: 1;
        }
        .canvas-bg {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -1;
            opacity: 0.1;
        }
        .timeline-item {
            cursor: pointer;
            transition: transform 0.3s ease-in-out, box-shadow 0.3s ease-in-out;
            transform-origin: left;
            position: relative;
            padding-left: 1.5rem;
        }
        .timeline-item::before {
            content: '';
            position: absolute;
            left: -31px;
            top: 50%;
            transform: translateY(-50%);
            width: 20px;
            height: 20px;
            border-radius: 50%;
            background-color: #1A1A1A;
            border: 4px solid #4891FE;
            transition: background-color 0.3s;
        }
        .timeline-item.active, .timeline-item:hover {
            transform: scale(1.1);
            box-shadow: 0 0 15px rgba(72, 145, 254, 0.6);
            z-index: 10;
        }
        .timeline-item.active::before, .timeline-item:hover::before {
            background-color: #4891FE;
        }
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 800px;
            margin-left: auto;
            margin-right: auto;
            height: 400px;
            max-height: 50vh;
        }
        @media (min-width: 768px) {
            .chart-container {
                height: 500px;
            }
        }
        .loading-dots span {
            display: inline-block;
            width: 8px;
            height: 8px;
            margin: 0 4px;
            border-radius: 50%;
            background-color: #4891FE;
            opacity: 0;
            animation: dot-fade 1.4s infinite ease-in-out;
        }
        .loading-dots span:nth-child(1) { animation-delay: 0s; }
        .loading-dots span:nth-child(2) { animation-delay: 0.2s; }
        .loading-dots span:nth-child(3) { animation-delay: 0.4s; }
        @keyframes dot-fade {
            0%, 80%, 100% { opacity: 0; }
            40% { opacity: 1; }
        }
        .tomorrow-font {
            font-family: 'Tomorrow', sans-serif;
        }
        #intro-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: #14171A;
            display: flex;
            justify-content: center;
            align-items: center;
            flex-direction: column;
            z-index: 100;
            transition: opacity 1s ease-out;
            opacity: 1;
        }
        #intro-bar {
            width: 80%;
            max-width: 500px;
            height: 80px;
            background: #1A1A1A;
            border: 2px solid #4891FE;
            border-radius: 10px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            transform: translateY(-100px);
            opacity: 0;
            animation: slide-in 1s forwards cubic-bezier(0.25, 0.46, 0.45, 0.94);
        }
        @keyframes slide-in {
            to {
                transform: translateY(0);
                opacity: 1;
            }
        }
        #intro-text, #intro-link {
            opacity: 0;
            animation: fade-in 1s forwards 1s;
        }
        @keyframes fade-in {
            to {
                opacity: 1;
            }
        }
        .cv-hint {
            border: 2px solid #FF0080;
            padding: 8px 16px;
            border-radius: 5px;
            text-decoration: none;
            transition: background-color 0.3s;
        }
        .cv-hint:hover {
            background-color: #FF0080;
        }
        .main-content {
            opacity: 0;
            transition: opacity 1s ease-in;
        }
        .main-content.visible {
            opacity: 1;
        }
    </style>
</head>
<body class="antialiased">
    <div id="intro-overlay">
        <div id="intro-bar" class="text-center text-[#F5F5F5]">
            <h2 class="text-3xl font-extrabold uppercase tomorrow-font">Ali Salman</h2>
            <p class="text-xs font-medium tomorrow-font mt-1">Interactive CV</p>
            <a id="intro-link" href="#" class="cv-hint text-sm font-semibold mt-4 text-[#FF0080] block mx-auto">Click to Enter</a>
        </div>
    </div>
    
    <div id="main-content" class="hidden">
        <canvas id="three-canvas" class="canvas-bg"></canvas>
        <div class="container mx-auto p-4 md:p-8 max-w-6xl relative z-10">

            <header class="text-center py-10 border-b-2 border-[#4891FE]">
                <h1 class="text-3xl md:text-5xl font-extrabold uppercase text-[#F5F5F5] tomorrow-font">Ali Salman</h1>
                <p class="text-lg md:text-xl font-medium text-[#4891FE] mt-2 tomorrow-font">Motion Graphic Designer</p>
                <div class="loading-dots flex justify-center mt-4">
                    <span></span><span></span><span></span>
                </div>
                <div class="flex justify-center items-center space-x-4 mt-4 text-sm">
                    <a href="https://vimeo.com/aligfx80" target="_blank" class="font-semibold text-[#4891FE] hover:text-[#FF0080] transition-colors duration-300">
                        <span>🎬</span> Portfolio
                    </a>
                    <a href="https://www.linkedin.com/in/aligfx80/" target="_blank" class="font-semibold text-[#4891FE] hover:text-[#FF0080] transition-colors duration-300">
                        <span>🔗</span> LinkedIn
                    </a>
                    <a href="mailto:aligfx@gmail.com" class="font-semibold text-[#4891FE] hover:text-[#FF0080] transition-colors duration-300">
                        <span>✉️</span> aligfx@gmail.com
                    </a>
                    <a href="full-cv.md" class="font-semibold text-[#4891FE] hover:text-[#FF0080] transition-colors duration-300">
                        <span>📄</span> Download Full CV
                    </a>
                </div>
            </header>

            <main class="mt-8">

                <section id="summary" class="text-center max-w-4xl mx-auto">
                    <h2 class="text-2xl font-bold mb-4 text-[#F5F5F5] tomorrow-font">Professional Summary</h2>
                    <p id="professional-summary-text" class="text-base text-[#F5F5F5] leading-relaxed">
                        A Motion Graphic Designer with 15+ years of extensive experience driving visual excellence and technical execution for major global broadcasters, including Sky News/Sport, Al Jazeera, MBC Group, and ITV. Highly specialized in real-time graphics production using Vizrt, alongside virtual environment design in Unreal Engine. Proven ability to thrive in demanding, multi-contract environments, consistently delivering dynamic, cross-platform motion templates that ensure efficiency and brand integrity.
                    </p>
                </section>

                <section id="experience" class="mt-16">
                    <h2 class="text-2xl font-bold text-center mb-10 text-[#F5F5F5] tomorrow-font">Career Journey</h2>
                    <div class="text-center mb-6 text-[#F5F5F5]">Click on any role in the timeline to view the details.</div>
                    <div class="md:grid md:grid-cols-12 md:gap-10">
                        <div id="timeline-nav" class="col-span-4">
                            <div class="relative pl-6 border-l-4 border-[#4891FE]">
                            </div>
                        </div>
                        <div class="col-span-8 mt-6 md:mt-0">
                            <div id="experience-details" class="bg-[#1A1A1A] p-6 rounded-2xl shadow-lg border border-[#4891FE] min-h-[250px] transition-all duration-500">
                                <h3 id="details-company" class="text-xl font-bold text-[#F5F5F5]"></h3>
                                <p id="details-role" class="text-base font-medium text-[#4891FE] mt-1"></p>
                                <p id="details-dates" class="text-xs text-[#4891FE] mb-4"></p>
                                <div id="details-description" class="text-[#F5F5F5] space-y-2 leading-relaxed text-sm"></div>
                            </div>
                        </div>
                    </div>
                </section>

                <section id="skills" class="mt-16">
                    <h2 class="text-2xl font-bold text-center mb-10 text-[#F5F5F5] tomorrow-font">Technical Skills & Expertise</h2>
                    <div class="bg-[#1A1A1A] p-6 rounded-2xl shadow-lg border border-[#4891FE]">
                        <div class="chart-container">
                            <canvas id="skillsChart"></canvas>
                        </div>
                        <div class="mt-8 grid grid-cols-2 md:grid-cols-4 gap-4 text-center text-sm">
                            <div>
                                <h4 class="font-bold text-base mb-1 text-[#F5F5F5] tomorrow-font">Social Media</h4>
                                <p class="text-[#F5F5F5]">Instagram, X, Snapchat, TikTok</p>
                            </div>
                            <div>
                                <h4 class="font-bold text-base mb-1 text-[#F5F5F5] tomorrow-font">Workflow</h4>
                                <p class="text-[#F5F5F5]">Mogrts & Templating</p>
                            </div>
                            <div>
                                <h4 class="font-bold text-base mb-1 text-[#F5F5F5] tomorrow-font">Specialisms</h4>
                                <p class="text-[#F5F5F5] tomorrow-font">Videowall Design</p>
                            </div>
                            <div>
                                <h4 class="font-bold text-base mb-1 text-[#F5F5F5] tomorrow-font">Languages</h4>
                                <p class="text-[#F5F5F5]">English & Arabic (Native)</p>
                            </div>
                        </div>
                    </div>
                </section>

            </main>

            <footer class="text-center mt-16 py-6 border-t-2 border-[#4891FE] text-sm">
                <p class="text-[#F5F5F5]">&copy; 2025 Ali Salman. All rights reserved.</p>
            </footer>

        </div>
    </div>
    <script>
        const experienceData = [
            {
                id: 'arabnews',
                company: 'Arab News',
                role: 'Graphic Designer',
                dates: 'Jan 2021 – Present (Full-Time)',
                description: `
                    <ul>
                        <li class="relative pl-4 before:content-['▸'] before:absolute before:left-0 before:text-[#4891FE]">Pioneered dynamic and responsive graphic templates for daily news stories across Instagram, Facebook, YouTube, and X.</li>
                        <li class="relative pl-4 before:content-['▸'] before:absolute before:left-0 before:text-[#4891FE]">Expertly managed cross-platform graphic adaptation, designing content for 9x16, 16x9, and 1x1 aspect ratios.</li>
                        <li class="relative pl-4 before:content-['▸'] before:absolute before:left-0 before:text-[#4891FE]">Strictly ensured all graphics adhere to brand safety, screen furniture, and design guidelines.</li>
                    </ul>
                `
            },
            {
                id: 'sky',
                company: 'Sky News / Sky Sports',
                role: 'Motion Graphic Designer',
                dates: 'Jan 2021 – Present (Long-term Freelance)',
                description: `
                    <ul>
                        <li class="relative pl-4 before:content-['▸'] before:absolute before:left-0 before:text-[#4891FE]">Specialized in creating and implementing Vizrt real-time graphics and developing virtual environments using Unreal Engine.</li>
                        <li class="relative pl-4 before:content-['▸'] before:absolute before:left-0 before:text-[#4891FE]">Improved production efficiency by creating reusable Mogrts and advanced graphic templates.</li>
                        <li class="relative pl-4 before:content-['▸'] before:absolute before:left-0 before:text-[#4891FE]">Elevated motion graphics for major shows, including the daily climate program.</li>
                    </ul>
                `
            },
            {
                id: 'alghad',
                company: 'Alghad TV',
                role: 'Senior Designer',
                dates: 'Sep 2014 - Jan 2021',
                description: `
                    <ul>
                        <li class="relative pl-4 before:content-['▸'] before:absolute before:left-0 before:text-[#4891FE]">Led real-time graphics design using Vizrt daily and integrated Stype Tracker to create complex virtual studio environments.</li>
                        <li class="relative pl-4 before:content-['▸'] before:absolute before:left-0 before:text-[#4891FE]">Created captivating motion graphics and animations for news segments (predominantly in Arabic), increasing viewer engagement.</li>
                    </ul>
                `
            },
            {
                id: 'aljazeera',
                company: 'Aljazeera English',
                role: 'Motion Graphic Designer',
                dates: '2015 - 2017',
                description: `
                    <ul>
                        <li class="relative pl-4 before:content-['▸'] before:absolute before:left-0 before:text-[#4891FE]">Led the creation of animation sequences and storyboards for the high-profile show <em>UpFront</em>.</li>
                        <li class="relative pl-4 before:content-['▸'] before:absolute before:left-0 before:text-[#4891FE]">Utilized Vizrt and Cinema 4D to create daily, high-quality graphics for the newsroom.</li>
                    </ul>
                `
            },
            {
                id: 'mbc',
                company: 'MBC Group',
                role: 'Motion Graphic Designer & Composer',
                dates: 'Apr 2007 - Jul 2013',
                description: `
                    <ul>
                         <li class="relative pl-4 before:content-['▸'] before:absolute before:left-0 before:text-[#4891FE]">Gained extensive broadcast experience at the Dubai Media City headquarters, delivering high-end graphics for major TV shows and top news stories.</li>
                        <li class="relative pl-4 before:content-['▸'] before:absolute before:left-0 before:text-[#4891FE]">Developed visual templates and composed graphics using Adobe After Effects and Vizrt.</li>
                    </ul>
                `
            },
            {
                id: 'itn',
                company: 'ITN',
                role: 'Contractor',
                dates: '2024 - Present',
                description: `<p>Working as a contractor on various projects, contributing templates and graphics for daily TV requests and digital platforms alongside full-time commitments.</p>`
            },
            {
                id: 'dazn',
                company: 'Freelance Project (DAZN/Ronaldo)',
                role: 'Motion Graphic Designer',
                dates: 'Sep 2024 - Jan 2025',
                description: `<p>Contracted by Chapter 3 (London) for a high-profile project for the DAZN streaming platform featuring football legend Cristiano Ronaldo and the Saudi Al Nassr football team.</p>`
            }
        ];

        document.addEventListener('DOMContentLoaded', () => {
            const timelineNav = document.getElementById('timeline-nav').querySelector('div');
            const detailsCompany = document.getElementById('details-company');
            const detailsRole = document.getElementById('details-role');
            const detailsDates = document.getElementById('details-dates');
            const detailsDescription = document.getElementById('details-description');
            
            const careerTimeline = [
                { id: 'arabnews', company: 'Arab News', role: 'Graphic Designer' },
                { id: 'sky', company: 'Sky News / Sport', role: 'Motion Graphic Designer' },
                { id: 'alghad', company: 'Alghad TV', role: 'Senior Designer' },
                { id: 'aljazeera', company: 'Aljazeera English', role: 'Motion Graphic Designer' },
                { id: 'mbc', company: 'MBC Group', role: 'Motion Graphic Designer' },
            ];

            const additionalExperience = [
                { id: 'itn', company: 'ITN', role: 'Contractor' },
                { id: 'dazn', company: 'Freelance Project', role: 'DAZN/Ronaldo' },
            ];

            let timelineHTML = '';
            
            timelineHTML += `<h3 class="text-base font-bold mb-3 text-[#F5F5F5] tomorrow-font">Core Experience</h3>`;
            careerTimeline.forEach(job => {
                timelineHTML += `
                    <div class="mb-6 relative timeline-item cursor-pointer" data-id="${job.id}">
                        <h4 class="font-bold text-base transition-colors duration-300 text-[#F5F5F5]">${job.company}</h4>
                        <p class="text-[#4891FE] text-xs">${job.role}</p>
                    </div>
                `;
            });
            
            timelineHTML += `<h3 class="text-base font-bold mb-3 mt-8 text-[#F5F5F5] tomorrow-font">Contracts & Freelance</h3>`;
            additionalExperience.forEach(job => {
                timelineHTML += `
                    <div class="mb-6 relative timeline-item cursor-pointer" data-id="${job.id}">
                        <h4 class="font-bold text-base transition-colors duration-300 text-[#F5F5F5]">${job.company}</h4>
                        <p class="text-[#4891FE] text-xs">${job.role}</p>
                    </div>
                `;
            });

            timelineNav.innerHTML = timelineHTML;

            const timelineItems = document.querySelectorAll('.timeline-item');

            function updateDetails(id) {
                const data = experienceData.find(item => item.id === id);
                if (data) {
                    detailsCompany.textContent = data.company;
                    detailsRole.textContent = data.role;
                    detailsDates.textContent = data.dates;
                    detailsDescription.innerHTML = data.description;

                    timelineItems.forEach(item => {
                        item.classList.toggle('active', item.dataset.id === id);
                    });
                }
            }

            timelineItems.forEach(item => {
                item.addEventListener('click', () => {
                    updateDetails(item.dataset.id);
                });
            });

            updateDetails('arabnews');

            const ctx = document.getElementById('skillsChart').getContext('2d');
            let originalBackgroundColors = [];

            const skillChart = new Chart(ctx, {
                type: 'bar',
                data: {
                    labels: ['Vizrt', 'Unreal Engine', 'After Effects', 'Cinema 4D', 'Blender', 'Stype Tracker'],
                    datasets: [{
                        label: 'Proficiency Level',
                        data: [95, 85, 98, 90, 80, 88],
                        backgroundColor: [
                            '#4891FE',
                            '#FF0080',
                            '#4891FE',
                            '#FF0080',
                            '#4891FE',
                            '#FF0080'
                        ],
                        borderRadius: 5,
                        borderWidth: 0
                    }]
                },
                options: {
                    indexAxis: 'y',
                    responsive: true,
                    maintainAspectRatio: false,
                    onHover: (event, chartElements, chart) => {
                        if (!originalBackgroundColors.length) {
                            originalBackgroundColors = chart.data.datasets[0].backgroundColor.slice();
                        }

                        if (chartElements.length) {
                            const index = chartElements[0].index;
                            const newColors = [...originalBackgroundColors];
                            
                            const gradient = ctx.createLinearGradient(0, 0, chart.chartArea.width, 0);
                            gradient.addColorStop(0, originalBackgroundColors[index]);
                            gradient.addColorStop(0.5, 'white');
                            gradient.addColorStop(1, originalBackgroundColors[index]);

                            newColors[index] = gradient;
                            chart.data.datasets[0].backgroundColor = newColors;
                        } else {
                            chart.data.datasets[0].backgroundColor = originalBackgroundColors;
                        }
                        chart.update();
                    },
                    plugins: {
                        legend: {
                            display: false
                        },
                        tooltip: {
                            enabled: true,
                            backgroundColor: '#1A1A1A',
                            titleFont: {
                                size: 14,
                                weight: 'bold',
                            },
                            bodyFont: {
                                size: 12
                            },
                            callbacks: {
                                label: function(context) {
                                    let label = context.dataset.label || '';
                                    if (label) {
                                        label += ': ';
                                    }
                                    if (context.parsed.x !== null) {
                                        let score = context.parsed.x;
                                        if (score >= 95) label += 'Expert';
                                        else if (score >= 85) label += 'Advanced';
                                        else label += 'Proficient';
                                    }
                                    return label;
                                }
                            }
                        }
                    },
                    scales: {
                        x: {
                            beginAtZero: true,
                            max: 100,
                            grid: {
                                display: false,
                                drawBorder: false,
                            },
                            ticks: {
                                display: false
                            }
                        },
                        y: {
                            grid: {
                                display: false,
                                drawBorder: false,
                            },
                            ticks: {
                                font: {
                                    size: 14,
                                    weight: '600'
                                },
                                color: '#F5F5F5'
                            }
                        }
                    }
                }
            });

            // Three.js animation
            const scene = new THREE.Scene();
            const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
            const renderer = new THREE.WebGLRenderer({ canvas: document.getElementById('three-canvas'), alpha: true });
            renderer.setSize(window.innerWidth, window.innerHeight);
            renderer.setPixelRatio(window.devicePixelRatio);

            const geometry = new THREE.DodecahedronGeometry(8);
            const material = new THREE.MeshBasicMaterial({ color: 0x4891FE, wireframe: true, transparent: true, opacity: 0.6 });
            const dodecahedron = new THREE.Mesh(geometry, material);
            scene.add(dodecahedron);

            camera.position.z = 15;

            const animate = () => {
                requestAnimationFrame(animate);
                dodecahedron.rotation.x += 0.005;
                dodecahedron.rotation.y += 0.005;
                renderer.render(scene, camera);
            };

            window.addEventListener('resize', () => {
                renderer.setSize(window.innerWidth, window.innerHeight);
                camera.aspect = window.innerWidth / window.innerHeight;
                camera.updateProjectionMatrix();
            });
            animate();

            const introLink = document.getElementById('intro-link');
            const introOverlay = document.getElementById('intro-overlay');
            const mainContent = document.getElementById('main-content');
            
            introLink.addEventListener('click', (e) => {
                e.preventDefault();
                introOverlay.style.opacity = '0';
                setTimeout(() => {
                    introOverlay.style.display = 'none';
                    mainContent.classList.remove('hidden');
                    mainContent.classList.add('visible');
                }, 1000); // Wait for the fade-out transition to complete
            });
        });
    </script>
</body>
</html>
