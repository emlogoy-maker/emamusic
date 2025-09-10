<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>EmaMusic</title>
    <!-- Tailwind CSS CDN for styling -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;700&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            background-color: #000;
            color: #fff;
        }
        .video-container {
            position: relative;
            width: 100%;
            padding-bottom: 56.25%; /* 16:9 Aspect Ratio */
            height: 0;
            overflow: hidden;
            border-radius: 1rem;
        }
        .video-container iframe,
        .video-container video {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
        }
        .hero-video {
            object-fit: cover;
            width: 100%;
            height: 100vh;
            position: absolute;
            top: 0;
            left: 0;
            z-index: -1;
        }
    </style>
</head>
<body class="bg-black text-white">

    <!-- Header & Navigation -->
    <header class="fixed top-0 left-0 right-0 z-50 bg-black bg-opacity-80 backdrop-blur-md">
        <nav class="container mx-auto px-4 py-4 flex justify-between items-center">
            <a href="#" class="text-3xl font-bold text-white transition-colors hover:text-red-500">
                EmaMusic
            </a>
            <div class="space-x-8 hidden md:flex">
                <a href="#inicio" class="text-white text-lg hover:text-red-500 transition-colors">Inicio</a>
                <a href="#videos" class="text-white text-lg hover:text-red-500 transition-colors">Videos</a>
                <a href="#acerca" class="text-white text-lg hover:text-red-500 transition-colors">Acerca de</a>
                <a href="#contacto" class="text-white text-lg hover:text-red-500 transition-colors">Contacto</a>
            </div>
            <!-- Mobile Menu Button (Hamburger) -->
            <button id="menu-button" class="md:hidden text-white focus:outline-none">
                <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7"></path>
                </svg>
            </button>
        </nav>
        <!-- Mobile Menu -->
        <div id="mobile-menu" class="hidden md:hidden bg-black text-center py-4">
            <a href="#inicio" class="block py-2 text-white hover:bg-gray-800 transition-colors">Inicio</a>
            <a href="#videos" class="block py-2 text-white hover:bg-gray-800 transition-colors">Videos</a>
            <a href="#acerca" class="block py-2 text-white hover:bg-gray-800 transition-colors">Acerca de</a>
            <a href="#contacto" class="block py-2 text-white hover:bg-gray-800 transition-colors">Contacto</a>
        </div>
    </header>

    <main>
        <!-- Hero Section with Video Background -->
        <section id="inicio" class="relative flex items-center justify-center text-center h-screen overflow-hidden">
            <!-- Video background (muted, autoplay, loop) -->
            <video autoplay muted loop playsinline class="hero-video">
                <source src="https://assets.mixkit.co/videos/preview/mixkit-girl-singing-into-a-microphone-4348-large.mp4" type="video/mp4">
            </video>
            <!-- Overlay content -->
            <div class="absolute inset-0 bg-black bg-opacity-70 flex flex-col justify-center items-center px-4">
                <h1 class="text-5xl md:text-7xl font-bold text-white mb-4">
                    EmaMusic
                </h1>
                <p class="text-xl md:text-2xl text-red-500 mb-8 max-w-2xl">
                    Descubre mi sonido, mi visión y mi arte a través de mis videos.
                </p>
                <a href="#videos" class="bg-red-600 hover:bg-red-700 text-white font-bold py-3 px-8 rounded-full transition-all duration-300 transform hover:scale-105 shadow-xl">
                    Explora los Videos
                </a>
            </div>
        </section>

        <!-- Videos Section -->
        <section id="videos" class="container mx-auto px-4 py-16">
            <h2 class="text-4xl md:text-5xl font-bold text-center text-white mb-12">Videos Recientes</h2>
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- Video Card 1 -->
                <div class="bg-gray-900 rounded-xl overflow-hidden shadow-2xl transition-transform transform hover:scale-105 group">
                    <div class="relative w-full cursor-pointer" onclick="openVideoModal('https://www.youtube.com/embed/dQw4w9WgXcQ')">
                        <img src="https://placehold.co/600x400/FF0000/FFFFFF?text=Video+1" alt="Video Thumbnail" class="w-full h-auto">
                        <!-- Play button overlay -->
                        <div class="absolute inset-0 flex items-center justify-center bg-black bg-opacity-50 opacity-0 group-hover:opacity-100 transition-opacity">
                            <svg class="w-16 h-16 text-white" fill="currentColor" viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg">
                                <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM9.555 7.168A1 1 0 008 8v4a1 1 0 001.555.832l3-2a1 1 0 000-1.664l-3-2z" clip-rule="evenodd"></path>
                            </svg>
                        </div>
                    </div>
                    <div class="p-6">
                        <h3 class="text-xl font-bold mb-2">Título de la Canción 1</h3>
                        <p class="text-gray-400 text-sm">Fecha de Lanzamiento</p>
                    </div>
                </div>

                <!-- Video Card 2 -->
                <div class="bg-gray-900 rounded-xl overflow-hidden shadow-2xl transition-transform transform hover:scale-105 group">
                    <div class="relative w-full cursor-pointer" onclick="openVideoModal('https://www.youtube.com/embed/oZ_11J5cQ5c')">
                        <img src="https://placehold.co/600x400/FFFFFF/FF0000?text=Video+2" alt="Video Thumbnail" class="w-full h-auto">
                        <div class="absolute inset-0 flex items-center justify-center bg-black bg-opacity-50 opacity-0 group-hover:opacity-100 transition-opacity">
                            <svg class="w-16 h-16 text-white" fill="currentColor" viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg">
                                <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM9.555 7.168A1 1 0 008 8v4a1 1 0 001.555.832l3-2a1 1 0 000-1.664l-3-2z" clip-rule="evenodd"></path>
                            </svg>
                        </div>
                    </div>
                    <div class="p-6">
                        <h3 class="text-xl font-bold mb-2">Título de la Canción 2</h3>
                        <p class="text-gray-400 text-sm">Fecha de Lanzamiento</p>
                    </div>
                </div>

                <!-- Video Card 3 -->
                <div class="bg-gray-900 rounded-xl overflow-hidden shadow-2xl transition-transform transform hover:scale-105 group">
                    <div class="relative w-full cursor-pointer" onclick="openVideoModal('https://www.youtube.com/embed/jNQXAC9IVRw')">
                        <img src="https://placehold.co/600x400/FF0000/FFFFFF?text=Video+3" alt="Video Thumbnail" class="w-full h-auto">
                        <div class="absolute inset-0 flex items-center justify-center bg-black bg-opacity-50 opacity-0 group-hover:opacity-100 transition-opacity">
                            <svg class="w-16 h-16 text-white" fill="currentColor" viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg">
                                <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM9.555 7.168A1 1 0 008 8v4a1 1 0 001.555.832l3-2a1 1 0 000-1.664l-3-2z" clip-rule="evenodd"></path>
                            </svg>
                        </div>
                    </div>
                    <div class="p-6">
                        <h3 class="text-xl font-bold mb-2">Título de la Canción 3</h3>
                        <p class="text-gray-400 text-sm">Fecha de Lanzamiento</p>
                    </div>
                </div>

                 <!-- Repeat for more video cards... -->
                <div class="bg-gray-900 rounded-xl overflow-hidden shadow-2xl transition-transform transform hover:scale-105 group">
                    <div class="relative w-full cursor-pointer" onclick="openVideoModal('https://www.youtube.com/embed/B_m_x5vK74k')">
                        <img src="https://placehold.co/600x400/FFFFFF/FF0000?text=Video+4" alt="Video Thumbnail" class="w-full h-auto">
                        <div class="absolute inset-0 flex items-center justify-center bg-black bg-opacity-50 opacity-0 group-hover:opacity-100 transition-opacity">
                            <svg class="w-16 h-16 text-white" fill="currentColor" viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg">
                                <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM9.555 7.168A1 1 0 008 8v4a1 1 0 001.555.832l3-2a1 1 0 000-1.664l-3-2z" clip-rule="evenodd"></path>
                            </svg>
                        </div>
                    </div>
                    <div class="p-6">
                        <h3 class="text-xl font-bold mb-2">Título de la Canción 4</h3>
                        <p class="text-gray-400 text-sm">Fecha de Lanzamiento</p>
                    </div>
                </div>

            </div>
        </section>

        <!-- About Section -->
        <section id="acerca" class="container mx-auto px-4 py-16 text-center">
            <h2 class="text-4xl md:text-5xl font-bold text-white mb-8">Acerca de EmaMusic</h2>
            <div class="bg-gray-900 rounded-xl p-8 shadow-2xl max-w-4xl mx-auto">
                <p class="text-gray-300 text-lg mb-4">
                    EmaMusic es mi espacio para compartir mi pasión y mi voz con el mundo. Cada canción y cada video es una ventana a mi alma, una historia contada a través de melodías. Mi música es una fusión de emociones y ritmos, diseñada para resonar contigo.
                </p>
                <p class="text-gray-300 text-lg">
                    Gracias por ser parte de este viaje. Explora los videos, sumérgete en el sonido y únete a la comunidad de EmaMusic.
                </p>
            </div>
        </section>

        <!-- Contact Section -->
        <section id="contacto" class="container mx-auto px-4 py-16 text-center">
            <h2 class="text-4xl md:text-5xl font-bold text-white mb-8">Contacto</h2>
            <div class="bg-gray-900 rounded-xl p-8 shadow-2xl max-w-2xl mx-auto">
                <p class="text-gray-300 text-lg mb-6">
                    Para colaboraciones o consultas, puedes encontrarme en mis redes sociales.
                </p>
                <div class="flex justify-center space-x-6">
                    <a href="#" class="text-white hover:text-red-500 transition-colors">
                        <!-- Instagram Icon -->
                        <svg class="w-8 h-8" fill="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                            <path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.253.148 4.656 1.411 4.794 4.648.058 1.265.07 1.645.07 4.849 0 3.205-.012 3.584-.07 4.85-.138 3.237-1.541 4.599-4.794 4.748-1.264.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.264-.149-4.657-1.511-4.795-4.748-.058-1.265-.07-1.645-.07-4.849 0-3.204.012-3.584.07-4.849.148-3.237 1.542-4.6 4.795-4.748 1.265-.058 1.644-.07 4.85-.07zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.216-6.417 2.38-6.634 6.749-.059 1.274-.07 1.693-.07 4.947 0 3.259.011 3.667.07 4.947.217 4.358 2.38 6.417 6.749 6.634 1.274.059 1.693.07 4.947.07 3.259 0 3.667-.014 4.947-.072 4.354-.216 6.418-2.38 6.634-6.749.059-1.274.07-1.693.07-4.947 0-3.259-.012-3.667-.07-4.947-.216-4.358-2.38-6.417-6.749-6.634-1.274-.059-1.693-.07-4.947-.07zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.162 6.162 6.162 6.162-2.759 6.162-6.162c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.791-4-4s1.791-4 4-4 4 1.791 4 4-1.791 4-4 4zm6.406-11.845c-.796 0-1.442.646-1.442 1.442s.646 1.442 1.442 1.442 1.442-.646 1.442-1.442-.646-1.442-1.442-1.442z"></path>
                        </svg>
                    </a>
                    <a href="#" class="text-white hover:text-red-500 transition-colors">
                        <!-- Twitter Icon -->
                        <svg class="w-8 h-8" fill="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                            <path d="M24 4.557c-.883.392-1.832.656-2.828.775 1.017-.609 1.798-1.574 2.165-2.724-.951.564-2.005.974-3.127 1.195-.897-.957-2.178-1.555-3.594-1.555-3.084 0-5.584 2.499-5.584 5.58c0 .438.049.866.145 1.28-4.64-2.32-8.756-4.908-11.51-8.157-.478.824-.753 1.777-.753 2.793 0 1.937.989 3.64 2.496 4.63-.918-.028-1.78-.28-2.54-.694v.07c0 2.706 1.929 4.959 4.49 5.464-.468.127-.96.195-1.46.195-.355 0-.697-.034-1.03-.098.711 2.227 2.783 3.844 5.228 3.89-1.916 1.496-4.324 2.39-6.953 2.39-.453 0-.897-.027-1.334-.078 2.476 1.581 5.418 2.505 8.586 2.505 10.29 0 15.914-8.525 15.914-15.914 0-.243-.004-.486-.013-.728.918-.665 1.706-1.498 2.333-2.443z"></path>
                        </svg>
                    </a>
                </div>
            </div>
        </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 py-8">
        <div class="container mx-auto px-4 text-center text-gray-400">
            <p>&copy; 2024 EmaMusic. Todos los derechos reservados.</p>
        </div>
    </footer>

    <!-- Video Modal (Hidden by default) -->
    <div id="video-modal" class="fixed inset-0 bg-black bg-opacity-90 z-50 hidden flex items-center justify-center p-4">
        <div class="relative w-full max-w-4xl bg-gray-900 rounded-lg shadow-xl">
            <!-- Close button -->
            <button onclick="closeVideoModal()" class="absolute top-4 right-4 text-white hover:text-red-500 transition-colors z-50">
                <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
                </svg>
            </button>
            <div class="video-container">
                <iframe id="video-player" src="" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
            </div>
        </div>
    </div>

    <!-- JavaScript to handle modal and mobile menu -->
    <script>
        const videoModal = document.getElementById('video-modal');
        const videoPlayer = document.getElementById('video-player');
        const mobileMenuButton = document.getElementById('menu-button');
        const mobileMenu = document.getElementById('mobile-menu');

        function openVideoModal(videoUrl) {
            videoPlayer.src = videoUrl + '?autoplay=1';
            videoModal.classList.remove('hidden');
            videoModal.classList.add('flex');
        }

        function closeVideoModal() {
            videoPlayer.src = '';
            videoModal.classList.add('hidden');
            videoModal.classList.remove('flex');
        }

        mobileMenuButton.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });

        // Close mobile menu on link click
        document.querySelectorAll('#mobile-menu a').forEach(link => {
            link.addEventListener('click', () => {
                mobileMenu.classList.add('hidden');
            });
        });
    </script>
</body>
</html>
