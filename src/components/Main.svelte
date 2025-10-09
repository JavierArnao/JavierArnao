<script>
    import Step from "./Step.svelte";

    let steps = [
        {   name: 'Development of a Thermal-Mechanical Optimisation of a Fighter Jet', 
            icon: 'fa-solid fa-jet-fighter', 
            href: "https://www.linkedin.com/in/javierarnao/"
        },
        {   name: 'Aerodynamic Design of Turning Vanes for an Aeroacoustic Turbulent Jet Facility', 
            icon: 'fa-solid fa-pen-to-square',
            href: "https://www.linkedin.com/in/javierarnao/"
        },
        {   name: 'European MALE RPAS', 
            icon: 'fa-solid fa-cogs',
            href: "https://www.linkedin.com/in/javierarnao/"
        },
        {   name: 'Airbus A350 Cargo Door', 
            icon: 'fa-solid fa-door-open',
            href: "https://www.linkedin.com/in/javierarnao/"
        },
        {   name: 'Airbus UpNext program', 
            icon: 'fa-solid fa-seedling',
            href: "https://www.linkedin.com/in/javierarnao/"
        },
    ]

    let benefits = [
        {   name: 'Strong technical competence', 
            description: 'I possess a strong foundation in aerodynamics, propulsion, and structural design, complemented by hands-on experience with advanced tools employed in the aerospace sector. I am confident in applying theoretical knowledge to practical aerospace problems, delivering accurate, reliable, and optimised solutions. My technical expertise ensures that I can contribute effectively to both civil and military aerospace projects from day one.'
        },
        {   name: 'Skilled problem-solver', 
            description: 'I thrive in complex, challenging environments where analytical thinking and creativity are essential. I approach technical problems methodically, identifying root causes and implementing innovative solutions. Whether optimizing structural performance, analyzing fluid dynamics, or resolving integration issues, I consistently aim to enhance efficiency, reduce risk, and improve project outcomes, ensuring solutions are both effective and practical.'
        },
        {   name: 'Collaborative and excellent teamworker', 
            description: 'I perform in multidisciplinary teams, taking care of clear communication and effective collaboration across design, engineering, and manufacturing departments. I actively contribute to discussions, support teammates in solving technical challenges, and ensure that all project elements integrate smoothly. My ability to collaborate efficiently enables the team to achieve robust, lightweight, and manufacturable solutions, even under tight deadlines.'
        },
        {   name: 'Fast learner with high adaptability', 
            description: 'I am highly adaptable and continuously seek opportunities to learn new tools, methods, and industry best practices. In fast-paced aerospace environments, I quickly absorb knowledge and apply it to novel challenges, whether designing innovative hydrogen storage solutions or optimizing aircraft systems. My appetite to learn and adapt ensures I remain effective in evolving projects and emerging technologies.'
        },
        {   name: 'Precise and quality-focused', 
            description: 'I maintain meticulous attention to detail in all aspects of my work, from design calculations and simulations to system integration and verification. I ensure compliance with aerospace safety standards, certifications, and quality requirements. By consistently prioritizing precision and thoroughness, I help deliver projects that meet stringent performance criteria while maintaining the highest standards of safety, reliability, and integrity.'
        },
        {   name: 'Bilingual', 
            description: "I am bilingual in <strong class='poppins text-violet-400'>English</strong> and <strong class='poppins text-violet-400'>Spanish</strong>, allowing precise communication of complex technical concepts in multidisciplinary aerospace teams. This proficiency enables accurate interpretation of engineering documentation, seamless collaboration on international projects, and effective reporting across cross-functional and cross-cultural environments."
        },
    ]
</script>

<main class="flex flex-col flex-1 p-4">
    <section 
        id="introPage" 
        class="grid grid-cols-1 lg:grid-cols-2 gap-10 py-8 sm:py-14"
    >
        <div 
            class="flex flex-col lg:justify-center text-center lg:text-left gap-6 md:gap-8 lg:gap-10"
        >
            <h2 class="font-semibold text-4xl sm:text-5xl md:text-6xl">
                Hi! I'm <span class="poppins text-violet-400">Javier</span> Arnao 
                <br/>M.S.
                <span class="poppins text-violet-400">Aerospace Engineer</span>
            </h2>
            <p class="text-base sm:text-lg md:text-xl">
                My <span class="text-violet-400">favorite tech</span> includes JMATLAB, CATIA, HyperMesh, OptiStruct, FlightStream, 
                Solid Edge, ABAQUS, ANSYS, Nastran, Proosis, MISES, 3D Experience, GasTurb, CyclePad, XFLR5, Paraview, VAMPzero, VPM, C and AMPL! 
            </p>
            <a 
                class="blueShadow mx-auto lg:mr-auto lg:ml-0 text-base sm:text-lg md:text-xl poppins relative overflow-hidden px-6 py-3 group 
                rounded-full bg-white text-slate-950 cursor-pointer" 
                href="https://www.linkedin.com/in/javierarnao/" 
                target="_blank"
            >
                <div 
                    class="absolute top-0 right-full w-full h-full bg-violet-400 opacity-20 group-hover:translate-x-full z-0 duration-200"
                >
                </div>
                <h4 class="relative z-9">Get in touch &rarr;</h4>
            </a>
        </div>
        <div class="relative shadow-2xl grid place-items-center">
            <img 
                src={"images/profile.png"} 
                alt="Profile illustration" 
                class="object-cover z-[2] max-h-[70vh]"/>
        </div>
    </section>



    <section id="projects" class="py-20 lg:py-32 flex flex-col gap-24">
        <div class="flex flex-col gap-2 text-center">
            <h6 class="text-lg sm:text-xl md:text-2xl">
                A few of my highlighted engineering projects.
            </h6>
            <h3 class="font-semibol text-3xl sm:text-4xl md:text-5xl">
                Curious to <span class="poppins text-violet-400">see</span> my work?
            </h3>
        </div>
        <!-- 
        <a
            href="https://www.youtube.com/watch?v=dQw4w9WgXcQ"
            target="_blank"
            class="mx-auto px-4 py-2 rounded-md border border-solid border-white flex items-center gap-2 -mb-4 
            sm:-mb-0 -mt-10 hover:border-violet-700 duration-200"
        >
            <i class="fa-regular fa-circle-play">
            </i>
            <p>
                Watch the video
            </p>
        </a>
        -->
        <div 
            class="grid grid-cols-1 lg:grid-cols-3 gap-12 lg:gap-10"
        >
            <Step step={steps[0]}>
                <p>
                    Creation of a 3D replica of the external and internal structure of the <strong class="text-violet-400">Eurofighter Typhoon</strong> 
                    using <strong class="text-violet-400">CATIA</strong> (CAD) software. 
                    Analysis of the <strong class="text-violet-400">most extreme operational scenarios</strong> of the Eurofighter Typhoon during flight and 
                    military manoeuvres. 
                    Simulation and evaluation of <strong class="text-violet-400">aerodynamic forces</strong> and <strong class="text-violet-400">thermal loads</strong> 
                    experienced by the structure through semi-empirical methods (NASA) and advanced CFD solvers such as <strong class="text-violet-400">ANSYS</strong> 
                    and <strong class="text-violet-400">FlightStream</strong>.
                    Development of a <strong class="text-violet-400">Finite Element</strong> (FE) model to perform precise meshing, material assignment, and 
                    boundary condition definition, with the use of cutting-edge FE and <strong class="text-violet-400">optimization</strong> softwares 
                    <strong class="text-violet-400">HyperMesh</strong> and <strong class="text-violet-400">OptiStruct</strong>.
                    Design and implementation of an optimization method to achieve an <strong class="text-violet-400">optimal structural weight solution</strong> 
                    subject to <strong class="text-violet-400">structural integrity</strong> and <strong class="text-violet-400">safety</strong> constraints.
                    Validation of the obtained results and final development of an optimized structural model by coupling thermal and aerodynamic
                    loads into the optimization process. 
                </p>
            </Step>
            <Step step={steps[1]}>
                <p>
                    Developed a <strong class="text-violet-400">MATLAB-based</strong> program for the advanced and precise design of 
                    <strong class="text-violet-400">turning vane airfoils</strong>, enabling parametric modification of key design variables.
                    Conducted <strong class="text-violet-400">aerodynamic analysis</strong> of a comprehensive turning vane airfoil database 
                    to <strong class="text-violet-400">optimise</strong> blade cascade <strong class="text-violet-400">performance</strong>, 
                    <strong class="text-violet-400">minimising</strong> flow <strong class="text-violet-400">distorsion</strong> and 
                    <strong class="text-violet-400">drag</strong> during directional changes.
                    <strong class="text-violet-400">Manufacturing</strong> blade prototypes via 3D printing using filament materials and 
                    integrate the entire <strong class="text-violet-400">turning vanes cascade</strong> with the aeroacoustic testing 
                    facility for performance evaluation.                    
                </p>
            </Step>
            <Step step={steps[2]}>
                <p>
                    Contributed to the <strong class="text-violet-400">Eurodrone MALE RPAS</strong> program, focusing on the design and 
                    integration of the <strong class="text-violet-400">nacelle</strong> and <strong class="text-violet-400">pylon</strong> 
                    assemblies through the use of <strong class="text-violet-400">3D Experience</strong> cutting-edge software. This role 
                    involved <strong class="text-violet-400">coordinating</strong> structural layouts, 
                    optimising interfaces between <strong class="text-violet-400">propulsion</strong> and 
                    <strong class="text-violet-400">aerodynamic</strong> systems, and ensuring <strong class="text-violet-400">compliance</strong> 
                    with stringent military and aerospace standards. Collaborated with multidisciplinary teams to achieve 
                    <strong class="text-violet-400">robust</strong>, <strong class="text-violet-400">lightweight</strong>, and 
                    <strong class="text-violet-400">manufacturable</strong> solutions within tight performance and safety requirements. Actively 
                    participated in design reviews, structural assessments, and the validation of configuration changes to guarantee full system 
                    compatibility. Supported continuous improvement of design methodologies and documentation practices to enhance project 
                    <strong class="text-violet-400">efficiency</strong> and <strong class="text-violet-400">reliability</strong>.
                </p>
            </Step>
            <div class="lg:col-span-3 flex justify-center gap-10 w-full">
                <Step step={steps[3]} class="w-full max-w-sm">
                    <p>
                        Contributed to the structural and mechanical design of the 
                        <strong class="text-violet-400">Airbus A350 Cargo Door</strong>, ensuring full compliance with 
                        stringent aerospace <strong class="text-violet-400">safety</strong>, 
                        <strong class="text-violet-400">functionality</strong>, and 
                        <strong class="text-violet-400">manufacturability</strong> standards. Participated in the 
                        <strong class="text-violet-400">development</strong> of <strong class="text-violet-400">composite</strong> and 
                        <strong class="text-violet-400">metallic components</strong>, optimizing 
                        <strong class="text-violet-400">structural performance</strong> while minimizing 
                        <strong class="text-violet-400">weight</strong> and <strong class="text-violet-400">production complexity</strong>.
                        Collaborated closely with multidisciplinary teams across stress, design, and manufacturing departments to refine 
                        mechanisms, interfaces, and load paths. Supported <strong class="text-violet-400">3D modelling</strong>  and digital 
                        mock-up validation using <strong class="text-violet-400">CATIA</strong>, and assisted in the verification of system 
                        integration and tolerance control. This experience reinforced strong technical expertise in aerostructures design, 
                        structural optimization, and certification-oriented development within a high-precision industrial environment.
                    </p>
                </Step>
                <Step step={steps[4]} class="w-full max-w-sm">
                    <p>
                        Participated in the <strong class="text-violet-400">Airbus UpNext hydrogen-powered aircraft program</strong>, 
                        contributing to the design, analysis, and integration of <strong class="text-violet-400">cryogenic hydrogen</strong> 
                        storage systems for <strong class="text-violet-400">next-generation sustainable</strong> aviation. Focused on the 
                        development of <strong class="text-violet-400">innovative hydrogen tank</strong> architectures, incorporating 
                        <strong class="text-violet-400">advanced composite materials</strong> and lightweight structural solutions to achieve 
                        <strong class="text-violet-400">optimal thermal</strong> thermal and <strong class="text-violet-400">mechanical</strong> 
                        performance. Collaborated with R&D and systems engineering teams to validate aerodynamic, thermal, and structural interfaces 
                        through advanced simulation tools. Supported conceptual design reviews and prototyping phases, ensuring compliance with 
                        environmental and safety regulations. This project strengthened expertise in aerospace innovation, sustainable propulsion 
                        technologies, and the transition toward zero-emission flight systems.
                    </p>
                </Step>
            </div>
        </div>
    </section>



    <section 
        id="about"
        class="py-20 pt-10 lg:pt-16 lg:py-32 flex flex-col gap-16 sm:gap-20 md:gap-24 relative"
    >
        <div
            class="flex flex-col gap-2 text-center relative before:absolute before:top-0 before:left-0 before:w-2/3 before:h-1.5
            before:bg-violet-700 after:absolute after:bottom-0 after:right-0 after:w-2/3 after:h-1.5
            after:bg-violet-700 py-4"
        >
            <h6
                class="text-lg sm:text-xl md:text-2xl"
            >
                Want to know more?
            </h6>
            <h3
                class="font-semibold text-3xl sm:text-4xl md:text-5xl"
            >
                A bit more 
                <span 
                    class="poppins text-violet-400"
                > 
                    about 
                </span>
                me.
            </h3>
        </div>
        <p
            class="mx-auto poppins font-semibold text-lg sm:text-xl md:text-2xl"
        >
            I am . . . 
        </p>
        <div
            class="flex flex-col gap-20 w-full mx-auto max-w-[800px]"
        >
            {#each benefits as benefit, index}
                <div class="flex gap-6 sm:gap-8">
                    <p class="poppins text-4xl sm:text-5xl md:text-6xl text-slate-500 font-semibold ">
                        0{index+1}
                    </p>
                    <div class="flex flex-col gap-6 sm:gap-8">
                        <h3 class="text-2xl sm:text-3xl md:text-5xl">
                            {benefit.name}
                        </h3>
                        <p>
                            {@html benefit.description}
                        </p>
                    </div>
                </div>
            {/each}
        </div>
        <h5 class="text-2xl sm:text-3xl font-semibold text-center poppins">
            The 
            <span class="text-violet-400 poppins">
                Complete
            </span>
            Package
        </h5>
        <div class="flex flex-col overflow-x-scroll gap-10 max-w-[800px] mx-auto w-full">
            <table class="bg-white text-slate-700 rounded text-center">
                <thead class="border-b border-solid border-slate-200">
                    <tr class="">
                        <th></th>
                        <th class="whitespace-nowrap p-2 px-4">
                            Candidate #1
                        </th>
                        <th class="whitespace-nowrap p-2 px-4">
                            Candidate #2
                        </th>
                        <th class="whitespace-nowrap p-2 px-4">
                            Candidate #3
                        </th>
                        <th class="whitespace-nowrap bg-violet-700 text-white p-4 px-8">
                            Me
                        </th>
                    </tr>
                </thead>
                <tbody>
                    <tr class="border-b border-solid border-slate-200">
                        <td class="border-r border-solid border-white pl-4 pr-8 py-4 font-semibold text-sm whitespace-nowrap">
                            Dedication
                        </td>
                        <td>
                            <i class="fa-solid fa-xmark text-slate-500">
                            </i>
                        </td>
                        <td>
                            <i class="fa-solid fa-check text-slate-500">
                            </i>
                        </td>
                        <td>
                            <i class="fa-solid fa-xmark text-slate-500">
                            </i>
                        </td>
                        <td>
                            <i class="fa-solid fa-check text-green-500">
                            </i>
                        </td>
                    </tr>
                    <tr class="border-b border-solid border-slate-200">
                        <td class="border-r border-solid border-white pl-4 pr-8 py-4 font-semibold text-sm whitespace-nowrap">
                            Critical Thought
                        </td>
                        <td>
                            <i class="fa-solid fa-xmark text-slate-500">
                            </i>
                        </td>
                        <td>
                            <i class="fa-solid fa-check text-slate-500">
                            </i>
                        </td>
                        <td>
                            <i class="fa-solid fa-check text-slate-500">
                            </i>
                        </td>
                        <td>
                            <i class="fa-solid fa-check text-green-500">
                            </i>
                        </td>
                    </tr>
                    <tr class="border-b border-solid border-slate-200">
                        <td class="border-r border-solid border-white pl-4 pr-8 py-4 font-semibold text-sm whitespace-nowrap">
                            Interpersonal Skills
                        </td>
                        <td>
                            <i class="fa-solid fa-check text-slate-500">
                            </i>
                        </td>
                        <td>
                            <i class="fa-solid fa-check text-slate-500">
                            </i>
                        </td>
                        <td>
                            <i class="fa-solid fa-xmark text-slate-500">
                            </i>
                        </td>
                        <td>
                            <i class="fa-solid fa-check text-green-500">
                            </i>
                        </td>
                    </tr>
                    <tr class="border-b border-solid border-slate-200">
                        <td class="border-r border-solid border-white pl-4 pr-8 py-4 font-semibold text-sm whitespace-nowrap">
                            Engineering ability
                        </td>
                        <td>
                            <i class="fa-solid fa-check text-slate-500">
                            </i>
                        </td>
                        <td>
                            <i class="fa-solid fa-xmark text-slate-500">
                            </i>
                        </td>
                        <td>
                            <i class="fa-solid fa-check text-slate-500">
                            </i>
                        </td>
                        <td>
                            <i class="fa-solid fa-check text-green-500">
                            </i>
                        </td>
                    </tr>
                </tbody>
            </table>
        </div>
        <div class="mx-auto -mt-12 italic sm:hidden opacity-50">
            <p>
                Scroll to see more &rarr;
            </p>
        </div>
        <p class="mx-auto">
            So why not invest?
        </p>
    </section>
</main>
