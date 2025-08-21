<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jargahon Girls' High School</title>
    <!-- Tailwind CSS for styling -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        /* Use the Inter font family */
        body {
            font-family: 'Inter', sans-serif;
        }
        /* Simple animation for cards on hover */
        .faculty-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);
        }
    </style>
</head>
<body class="bg-gray-50 text-gray-800">

    <!-- Header and Navigation Bar -->
    <header class="bg-white shadow-md sticky top-0 z-50">
        <nav class="container mx-auto px-6 py-4 flex justify-between items-center">
            <a href="#home" class="text-xl font-bold text-teal-600">Jargahon Girls' High School</a>
            <div class="hidden md:flex space-x-6">
                <a href="#home" class="text-gray-600 hover:text-teal-600 transition duration-300">Home</a>
                <a href="#faculty" class="text-gray-600 hover:text-teal-600 transition duration-300">Faculty & Staff</a>
                <a href="#classes" class="text-gray-600 hover:text-teal-600 transition duration-300">Classes</a>
                <a href="#contact" class="text-gray-600 hover:text-teal-600 transition duration-300">Contact</a>
            </div>
            <!-- Mobile Menu Button -->
            <button id="mobile-menu-button" class="md:hidden focus:outline-none">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7"></path></svg>
            </button>
        </nav>
        <!-- Mobile Menu -->
        <div id="mobile-menu" class="hidden md:hidden px-6 pb-4">
            <a href="#home" class="block py-2 text-gray-600 hover:text-teal-600">Home</a>
            <a href="#faculty" class="block py-2 text-gray-600 hover:text-teal-600">Faculty & Staff</a>
            <a href="#classes" class="block py-2 text-gray-600 hover:text-teal-600">Classes</a>
            <a href="#contact" class="block py-2 text-gray-600 hover:text-teal-600">Contact</a>
        </div>
    </header>

    <main>
        <!-- Home Section -->
        <section id="home" class="py-20 bg-white">
            <div class="container mx-auto px-6 text-center">
                <div class="max-w-4xl mx-auto">
                    <h1 class="text-4xl md:text-5xl font-bold text-gray-900 mb-4">Jargahon Girls' High School</h1>
                    <p class="text-lg text-gray-600 mb-2">Address: Ruhea, Thakurgaon</p>
                    <p class="text-lg text-gray-600 mb-8">Established: 2025</p>
                    
                    <div class="bg-teal-50 border-l-4 border-teal-500 p-6 rounded-r-lg text-left mb-12">
                        <h3 class="text-2xl font-semibold text-teal-800 mb-3">Our Goal</h3>
                        <p class="text-gray-700 leading-relaxed">
                            Committed to nation-building as an ideal educational institution by producing competent, honest, and value-based citizens who will play a positive role in the future development of the country and society.
                        </p>
                    </div>
                    
                    <div class="text-left bg-white p-6 rounded-lg shadow-sm border border-gray-200">
                         <h3 class="text-2xl font-semibold text-gray-800 mb-3">Principal's Message</h3>
                         <p class="text-gray-700">
                            Welcome to our school. We are dedicated to providing the best education and fostering a supportive environment for our students.
                         </p>
                         <p class="mt-4 font-semibold text-gray-900">Dr. Mansur Hallaz</p>
                         <p class="text-sm text-gray-500">Principal</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- Faculty & Staffs Section -->
        <section id="faculty" class="py-20">
            <div class="container mx-auto px-6">
                <h2 class="text-3xl font-bold text-center mb-12">Our Dedicated Faculty & Staff</h2>
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8">
                    <!-- Faculty Card: Bangla -->
                    <div class="faculty-card bg-white rounded-lg shadow-md p-6 text-center transition duration-300">
                        <h3 class="text-xl font-bold text-teal-600 mb-2">Bangla</h3>
                        <p class="text-gray-700 text-lg">Abul Fazal Parom</p>
                    </div>
                    <!-- Faculty Card: English -->
                    <div class="faculty-card bg-white rounded-lg shadow-md p-6 text-center transition duration-300">
                        <h3 class="text-xl font-bold text-teal-600 mb-2">English</h3>
                        <p class="text-gray-700 text-lg">Imran Hasan</p>
                    </div>
                    <!-- Faculty Card: ICT -->
                    <div class="faculty-card bg-white rounded-lg shadow-md p-6 text-center transition duration-300">
                        <h3 class="text-xl font-bold text-teal-600 mb-2">ICT</h3>
                        <p class="text-gray-700 text-lg">Sadhin Khan</p>
                    </div>
                    <!-- Faculty Card: Bangladesh and Global studies -->
                    <div class="faculty-card bg-white rounded-lg shadow-md p-6 text-center transition duration-300">
                        <h3 class="text-xl font-bold text-teal-600 mb-2">Bangladesh & Global Studies</h3>
                        <p class="text-gray-700 text-lg">Salman Khan</p>
                    </div>
                    <!-- Faculty Card: Islamic And Moral Education -->
                    <div class="faculty-card bg-white rounded-lg shadow-md p-6 text-center transition duration-300">
                        <h3 class="text-xl font-bold text-teal-600 mb-2">Islamic & Moral Education</h3>
                        <p class="text-gray-700 text-lg">Shahrukh Khan</p>
                    </div>
                    <!-- Faculty Card: Physics -->
                    <div class="faculty-card bg-white rounded-lg shadow-md p-6 text-center transition duration-300">
                        <h3 class="text-xl font-bold text-teal-600 mb-2">Physics</h3>
                        <p class="text-gray-700 text-lg">Dr. Mansur Hallaz</p>
                    </div>
                    <!-- Faculty Card: Chemistry -->
                    <div class="faculty-card bg-white rounded-lg shadow-md p-6 text-center transition duration-300">
                        <h3 class="text-xl font-bold text-teal-600 mb-2">Chemistry</h3>
                        <p class="text-gray-700 text-lg">Jisan Al Shakib</p>
                    </div>
                    <!-- Faculty Card: Biology -->
                    <div class="faculty-card bg-white rounded-lg shadow-md p-6 text-center transition duration-300">
                        <h3 class="text-xl font-bold text-teal-600 mb-2">Biology</h3>
                        <p class="text-gray-700 text-lg">Saif</p>
                    </div>
                    <!-- Faculty Card: Math -->
                    <div class="faculty-card bg-white rounded-lg shadow-md p-6 text-center transition duration-300">
                        <h3 class="text-xl font-bold text-teal-600 mb-2">Math</h3>
                        <p class="text-gray-700 text-lg">Forid</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- Classes Section -->
        <section id="classes" class="py-20 bg-white">
            <div class="container mx-auto px-6">
                <h2 class="text-3xl font-bold text-center mb-12">Student Enrollment by Class</h2>
                <div class="max-w-4xl mx-auto space-y-6">
                    <!-- Class 6 -->
                    <div class="bg-gray-50 p-6 rounded-lg border border-gray-200">
                        <h3 class="text-2xl font-semibold text-gray-800">Class 6</h3>
                        <p class="text-gray-600 mt-2">Total Students: <span class="font-bold text-teal-600">40</span></p>
                        <p class="text-gray-600">Girls: 20 | Boys: 20</p>
                    </div>
                    <!-- Class 7 -->
                    <div class="bg-gray-50 p-6 rounded-lg border border-gray-200">
                        <h3 class="text-2xl font-semibold text-gray-800">Class 7</h3>
                        <p class="text-gray-600 mt-2">Total Students: <span class="font-bold text-teal-600">50</span></p>
                        <p class="text-gray-600">Girls: 20 | Boys: 30</p>
                    </div>
                    <!-- Class 8 -->
                    <div class="bg-gray-50 p-6 rounded-lg border border-gray-200">
                        <h3 class="text-2xl font-semibold text-gray-800">Class 8</h3>
                        <p class="text-gray-600 mt-2">Total Students: <span class="font-bold text-teal-600">70</span></p>
                        <p class="text-gray-600">Girls: 20 | Boys: 50</p>
                    </div>
                    <!-- Class 9 -->
                    <div class="bg-gray-50 p-6 rounded-lg border border-gray-200">
                        <h3 class="text-2xl font-semibold text-gray-800">Class 9</h3>
                        <p class="text-gray-600 mt-2">Total Students: <span class="font-bold text-teal-600">50</span></p>
                        <p class="text-gray-600">Girls: 30 | Boys: 20</p>
                    </div>
                    <!-- Class 10 -->
                    <div class="bg-gray-50 p-6 rounded-lg border border-gray-200">
                        <h3 class="text-2xl font-semibold text-gray-800">Class 10</h3>
                        <p class="text-gray-600 mt-2">Total Students: <span class="font-bold text-teal-600">40</span></p>
                        <p class="text-gray-600">Girls: 20 | Boys: 20</p>
                    </div>
                </div>
            </div>
        </section>
        
        <!-- Contact Section -->
        <section id="contact" class="py-20">
            <div class="container mx-auto px-6 text-center">
                <h2 class="text-3xl font-bold text-center mb-8">Get In Touch</h2>
                <p class="text-lg text-gray-600 mb-4">We'd love to hear from you. Please feel free to contact us.</p>
                <div class="inline-block bg-white p-6 rounded-lg shadow-md border border-gray-200">
                    <p class="text-lg font-semibold">Phone: <a href="tel:017XXXXXXX" class="text-teal-600 hover:underline">017XXXXXXX</a></p>
                    <p class="text-lg font-semibold mt-2">Email: <a href="mailto:jhargahongirlshighschool@gmail.com" class="text-teal-600 hover:underline">jhargahongirlshighschool@gmail.com</a></p>
                </div>
            </div>
        </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-800 text-white py-6">
        <div class="container mx-auto px-6 text-center">
            <p>&copy; 2025 Jargahon Girls' High School. All Rights Reserved.</p>
        </div>
    </footer>

    <script>
        // JavaScript for mobile menu toggle
        const mobileMenuButton = document.getElementById('mobile-menu-button');
        const mobileMenu = document.getElementById('mobile-menu');

        mobileMenuButton.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });

        // Close mobile menu when a link is clicked
        const mobileLinks = mobileMenu.getElementsByTagName('a');
        for (let link of mobileLinks) {
            link.addEventListener('click', () => {
                mobileMenu.classList.add('hidden');
            });
        }
    </script>
</body>
</html>
