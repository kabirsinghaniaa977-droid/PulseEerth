```html
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Aura & Velvet | Luxury Girls Hair Salon & Beauty Parlour</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        salon: {
                            pink: '#fce4ec',
                            softpink: '#f8bbd0',
                            rosegold: '#d4af37',
                            rosegoldlight: '#f3e5ab',
                            champagne: '#fbf7f4',
                            beige: '#f5ebe0',
                            charcoal: '#232323',
                            muted: '#666666'
                        }
                    },
                    fontFamily: {
                        serif: ['Playfair Display', 'Georgia', 'serif'],
                        sans: ['Plus Jakarta Sans', 'sans-serif']
                    }
                }
            }
        }
    </script>
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,600;0,700;1,400&family=Plus+Jakarta+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <!-- FontAwesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <style>
        body {
            font-family: 'Plus Jakarta Sans', sans-serif;
            background-color: #fbf7f4;
            color: #232323;
        }
        .font-serif {
            font-family: 'Playfair Display', Georgia, serif;
        }
        .glassmorphism {
            background: rgba(255, 255, 255, 0.45);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.6);
        }
        .glassmorphism-dark {
            background: rgba(35, 35, 35, 0.7);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
        .text-gradient {
            background: linear-gradient(135deg, #b8860b 0%, #e6ca65 50%, #aa771c 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .btn-rosegold {
            background: linear-gradient(135deg, #d4af37 0%, #edc967 100%);
            color: #1a1a1a;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(212, 175, 55, 0.3);
        }
        .btn-rosegold:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 25px rgba(212, 175, 55, 0.5);
        }
        /* Custom scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #fbf7f4;
        }
        ::-webkit-scrollbar-thumb {
            background: #d4af37;
            border-radius: 4px;
        }
    </style>
</head>
<body class="overflow-x-hidden">

    <!-- TOP ANNOUNCEMENT BAR -->
    <div class="bg-salon-charcoal text-salon-champagne py-2 text-xs md:text-sm text-center font-medium tracking-wide">
        <i class="fa-solid fa-sparkles text-salon-rosegold mr-2"></i>
        <span>Festive Glam Special: Get 20% OFF on Balayage & Hydra-Facial combos! Code: <strong class="text-salon-rosegold">AURA20</strong></span>
    </div>

    <!-- NAVBAR -->
    <nav class="sticky top-0 z-40 glassmorphism transition-all duration-300 border-b border-rose-100/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-20">
                <!-- LOGO -->
                <a href="#" class="flex items-center gap-3 group">
                    <div class="w-10 h-10 rounded-full bg-salon-charcoal text-salon-rosegold flex items-center justify-center font-serif text-xl font-bold shadow-md group-hover:scale-105 transition-transform">
                        AV
                    </div>
                    <div>
                        <span class="font-serif text-2xl font-bold tracking-wider text-salon-charcoal block leading-none">AURA & VELVET</span>
                        <span class="text-[10px] tracking-[0.2em] text-salon-rosegold uppercase font-semibold">Hair Studio & Beauty Lounge</span>
                    </div>
                </a>

                <!-- DESKTOP NAV LINKS -->
                <div class="hidden md:flex items-center space-x-8 font-medium text-sm tracking-wider uppercase">
                    <a href="#services" class="hover:text-salon-rosegold transition-colors">Services</a>
                    <a href="#lookbook" class="hover:text-salon-rosegold transition-colors">Lookbook</a>
                    <a href="#transformations" class="hover:text-salon-rosegold transition-colors">Before & After</a>
                    <a href="#reviews" class="hover:text-salon-rosegold transition-colors">Reviews</a>
                    <a href="#contact" class="hover:text-salon-rosegold transition-colors">Contact</a>
                </div>

                <!-- BOOK BUTTON -->
                <div class="hidden md:block">
                    <button onclick="openBookingModal()" class="btn-rosegold px-6 py-2.5 rounded-full font-semibold text-sm tracking-wider uppercase">
                        <i class="fa-regular fa-calendar-check mr-2"></i>Book Now
                    </button>
                </div>

                <!-- MOBILE MENU BUTTON -->
                <div class="md:hidden">
                    <button id="mobile-menu-btn" class="text-salon-charcoal hover:text-salon-rosegold focus:outline-none p-2">
                        <i class="fa-solid fa-bars text-2xl"></i>
                    </button>
                </div>
            </div>
        </div>

        <!-- MOBILE NAV MENU -->
        <div id="mobile-menu" class="hidden md:hidden bg-salon-champagne border-b border-rose-100 px-4 pt-2 pb-6 space-y-3">
            <a href="#services" class="block px-3 py-2 text-base font-medium hover:text-salon-rosegold" onclick="toggleMobileMenu()">Services</a>
            <a href="#lookbook" class="block px-3 py-2 text-base font-medium hover:text-salon-rosegold" onclick="toggleMobileMenu()">Lookbook</a>
            <a href="#transformations" class="block px-3 py-2 text-base font-medium hover:text-salon-rosegold" onclick="toggleMobileMenu()">Before & After</a>
            <a href="#reviews" class="block px-3 py-2 text-base font-medium hover:text-salon-rosegold" onclick="toggleMobileMenu()">Reviews</a>
            <a href="#contact" class="block px-3 py-2 text-base font-medium hover:text-salon-rosegold" onclick="toggleMobileMenu()">Contact</a>
            <button onclick="openBookingModal(); toggleMobileMenu();" class="w-full mt-2 btn-rosegold py-3 rounded-xl font-semibold text-sm uppercase tracking-wider">
                Book Appointment
            </button>
        </div>
    </nav>

    <!-- HERO SECTION -->
    <section class="relative min-h-[90vh] flex items-center justify-center overflow-hidden py-16 lg:py-0">
        <!-- Hero Background Image Carousel Simulation -->
        <div class="absolute inset-0 z-0">
            <img src="https://images.unsplash.com/photo-1562322140-8baeececf3df?q=80&w=2000&auto=format&fit=crop" 
                 alt="Luxury Salon Interior" 
                 class="w-full h-full object-cover object-center filter brightness-[0.45]">
            <div class="absolute inset-0 bg-gradient-to-t from-salon-champagne via-transparent to-black/60"></div>
        </div>

        <div class="relative z-10 max-w-5xl mx-auto px-4 text-center text-white">
            <span class="inline-block py-1 px-4 rounded-full glassmorphism text-salon-rosegoldlight text-xs md:text-sm font-semibold tracking-widest uppercase mb-6 border border-salon-rosegold/30">
                ✨ High-Fashion Haircuts & Luxury Skincare
            </span>
            
            <h1 class="font-serif text-4xl sm:text-6xl md:text-7xl font-bold tracking-tight mb-6 leading-tight">
                Elevate Your Style: <br>
                <span class="italic font-normal text-salon-rosegoldlight">Premium Haircraft</span> & Bespoke Beauty
            </h1>
            
            <p class="max-w-2xl mx-auto text-base sm:text-lg text-gray-200 font-light mb-10 leading-relaxed">
                Transforming everyday looks into fashion-forward statements. Specialized in trendy cuts, balayage masteristry, glowing facials, and complete aesthetic pampering for women.
            </p>

            <div class="flex flex-col sm:flex-row items-center justify-center gap-4 sm:gap-6">
                <button onclick="openBookingModal()" class="w-full sm:w-auto btn-rosegold px-8 py-4 rounded-full font-bold text-sm tracking-widest uppercase flex items-center justify-center gap-2">
                    <span>Book Your Appointment</span>
                    <i class="fa-solid fa-arrow-right text-xs"></i>
                </button>
                <a href="#services" class="w-full sm:w-auto px-8 py-4 rounded-full font-semibold text-sm tracking-widest uppercase border border-white/60 hover:bg-white/10 transition-all text-white flex items-center justify-center">
                    Explore Services
                </a>
            </div>

            <!-- Stats Bar -->
            <div class="mt-16 grid grid-cols-2 md:grid-cols-4 gap-4 max-w-4xl mx-auto glassmorphism-dark p-6 rounded-2xl text-salon-champagne">
                <div class="p-2">
                    <p class="font-serif text-2xl sm:text-3xl font-bold text-salon-rosegold">12,000+</p>
                    <p class="text-xs uppercase tracking-wider text-gray-300 mt-1">Happy Clients</p>
                </div>
                <div class="p-2 border-l border-white/10">
                    <p class="font-serif text-2xl sm:text-3xl font-bold text-salon-rosegold">15+</p>
                    <p class="text-xs uppercase tracking-wider text-gray-300 mt-1">Master Stylists</p>
                </div>
                <div class="p-2 border-l border-white/10">
                    <p class="font-serif text-2xl sm:text-3xl font-bold text-salon-rosegold">4.9 ★</p>
                    <p class="text-xs uppercase tracking-wider text-gray-300 mt-1">Google Rating</p>
                </div>
                <div class="p-2 border-l border-white/10">
                    <p class="font-serif text-2xl sm:text-3xl font-bold text-salon-rosegold">100%</p>
                    <p class="text-xs uppercase tracking-wider text-gray-300 mt-1">Hygienic & Organic</p>
                </div>
            </div>
        </div>
    </section>

    <!-- SERVICES SHOWCASE SECTION -->
    <section id="services" class="py-20 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center max-w-3xl mx-auto mb-16">
            <span class="text-xs uppercase font-bold tracking-widest text-salon-rosegold block mb-2">Signature Experience</span>
            <h2 class="font-serif text-3xl sm:text-5xl font-bold text-salon-charcoal mb-4">Crafted Hair & Beauty Services</h2>
            <div class="w-16 h-0.5 bg-salon-rosegold mx-auto mb-6"></div>
            <p class="text-salon-muted text-sm sm:text-base">Designed for the modern woman. Choose from our curated menu of high-precision haircutting, luxury coloring, skin hydrations, and full-body parlour care.</p>
        </div>

        <!-- Service Category Tabs -->
        <div class="flex justify-center mb-12">
            <div class="inline-flex p-1.5 rounded-full bg-salon-beige/60 border border-salon-pink/40">
                <button id="tab-hair-btn" onclick="switchTab('hair')" class="px-6 py-3 rounded-full text-xs sm:text-sm font-bold uppercase tracking-wider transition-all bg-salon-charcoal text-white shadow-md">
                    <i class="fa-solid fa-scissors mr-2"></i>Hair Studio
                </button>
                <button id="tab-beauty-btn" onclick="switchTab('beauty')" class="px-6 py-3 rounded-full text-xs sm:text-sm font-bold uppercase tracking-wider transition-all text-salon-charcoal hover:text-salon-rosegold">
                    <i class="fa-solid fa-spa mr-2"></i>Beauty & Aesthetics
                </button>
            </div>
        </div>

        <!-- HAIR STUDIO SERVICES GRID -->
        <div id="hair-services" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Service Card 1 -->
            <div class="bg-white rounded-3xl overflow-hidden border border-rose-100/60 shadow-sm hover:shadow-xl transition-all duration-300 group">
                <div class="relative h-64 overflow-hidden">
                    <img src="https://images.unsplash.com/photo-1560869713-7d0a29430803?q=80&w=800&auto=format&fit=crop" 
                         alt="Trend Haircuts" 
                         class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                    <div class="absolute top-4 right-4 bg-salon-charcoal text-salon-rosegold text-xs font-bold py-1.5 px-3 rounded-full uppercase tracking-wider">
                        From $45
                    </div>
                </div>
                <div class="p-6 sm:p-8">
                    <h3 class="font-serif text-xl font-bold text-salon-charcoal mb-2">High-Fashion Cut & Styling</h3>
                    <p class="text-salon-muted text-xs sm:text-sm mb-4 leading-relaxed">
                        Butterfly layers, Korean curtain bangs, classic shag, or precision bobs customized according to your face structure.
                    </p>
                    <ul class="text-xs text-salon-charcoal/80 space-y-2 mb-6 border-t border-gray-100 pt-4">
                        <li class="flex items-center"><i class="fa-solid fa-check text-salon-rosegold mr-2"></i> Personalized Styling Consultation</li>
                        <li class="flex items-center"><i class="fa-solid fa-check text-salon-rosegold mr-2"></i> Luxury Hair Wash & Blowout</li>
                    </ul>
                    <button onclick="openBookingModal('High-Fashion Cut & Styling')" class="w-full py-3 border border-salon-charcoal rounded-full text-xs font-bold uppercase tracking-wider hover:bg-salon-charcoal hover:text-white transition-colors">
                        Book This Service
                    </button>
                </div>
            </div>

            <!-- Service Card 2 -->
            <div class="bg-white rounded-3xl overflow-hidden border border-rose-100/60 shadow-sm hover:shadow-xl transition-all duration-300 group">
                <div class="relative h-64 overflow-hidden">
                    <img src="https://images.unsplash.com/photo-1522337360788-8b13dee7a37e?q=80&w=800&auto=format&fit=crop" 
                         alt="Balayage Hair Color" 
                         class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                    <div class="absolute top-4 right-4 bg-salon-charcoal text-salon-rosegold text-xs font-bold py-1.5 px-3 rounded-full uppercase tracking-wider">
                        From $120
                    </div>
                </div>
                <div class="p-6 sm:p-8">
                    <h3 class="font-serif text-xl font-bold text-salon-charcoal mb-2">Balayage & Global Coloring</h3>
                    <p class="text-salon-muted text-xs sm:text-sm mb-4 leading-relaxed">
                        Seamless hand-painted highlights, dimensional caramel, honey blonde, and vibrant glossing treatments.
                    </p>
                    <ul class="text-xs text-salon-charcoal/80 space-y-2 mb-6 border-t border-gray-100 pt-4">
                        <li class="flex items-center"><i class="fa-solid fa-check text-salon-rosegold mr-2"></i> Zero-damage Ammonia-free Dyes</li>
                        <li class="flex items-center"><i class="fa-solid fa-check text-salon-rosegold mr-2"></i> Post-color Toner & Shine Treatment</li>
                    </ul>
                    <button onclick="openBookingModal('Balayage & Global Coloring')" class="w-full py-3 border border-salon-charcoal rounded-full text-xs font-bold uppercase tracking-wider hover:bg-salon-charcoal hover:text-white transition-colors">
                        Book This Service
                    </button>
                </div>
            </div>

            <!-- Service Card 3 -->
            <div class="bg-white rounded-3xl overflow-hidden border border-rose-100/60 shadow-sm hover:shadow-xl transition-all duration-300 group">
                <div class="relative h-64 overflow-hidden">
                    <img src="https://images.unsplash.com/photo-1519699047748-de8e457a634e?q=80&w=800&auto=format&fit=crop" 
                         alt="Hair Spa Keratin" 
                         class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                    <div class="absolute top-4 right-4 bg-salon-charcoal text-salon-rosegold text-xs font-bold py-1.5 px-3 rounded-full uppercase tracking-wider">
                        From $80
                    </div>
                </div>
                <div class="p-6 sm:p-8">
                    <h3 class="font-serif text-xl font-bold text-salon-charcoal mb-2">Keratin & Protein Rebuilding</h3>
                    <p class="text-salon-muted text-xs sm:text-sm mb-4 leading-relaxed">
                        Deep conditioning, anti-frizz smoothing, Olaplex bond repair, and scalp rejuvenation therapies.
                    </p>
                    <ul class="text-xs text-salon-charcoal/80 space-y-2 mb-6 border-t border-gray-100 pt-4">
                        <li class="flex items-center"><i class="fa-solid fa-check text-salon-rosegold mr-2"></i> Smooth & Frizz-Free Up To 3 Months</li>
                        <li class="flex items-center"><i class="fa-solid fa-check text-salon-rosegold mr-2"></i> Deep Scalp Steam Massage</li>
                    </ul>
                    <button onclick="openBookingModal('Keratin & Protein Rebuilding')" class="w-full py-3 border border-salon-charcoal rounded-full text-xs font-bold uppercase tracking-wider hover:bg-salon-charcoal hover:text-white transition-colors">
                        Book This Service
                    </button>
                </div>
            </div>
        </div>

        <!-- BEAUTY & AESTHETICS SERVICES GRID (Hidden by default) -->
        <div id="beauty-services" class="hidden grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Service Card 4 -->
            <div class="bg-white rounded-3xl overflow-hidden border border-rose-100/60 shadow-sm hover:shadow-xl transition-all duration-300 group">
                <div class="relative h-64 overflow-hidden">
                    <img src="https://images.unsplash.com/photo-1570172619644-dfd03ed5d881?q=80&w=800&auto=format&fit=crop" 
                         alt="Glowing Facial" 
                         class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                    <div class="absolute top-4 right-4 bg-salon-charcoal text-salon-rosegold text-xs font-bold py-1.5 px-3 rounded-full uppercase tracking-wider">
                        From $65
                    </div>
                </div>
                <div class="p-6 sm:p-8">
                    <h3 class="font-serif text-xl font-bold text-salon-charcoal mb-2">Hydra-Glow & Organic Facials</h3>
                    <p class="text-salon-muted text-xs sm:text-sm mb-4 leading-relaxed">
                        Deep pore cleaning, botanical hydration spas, vitamin C glow boosters, and anti-aging ja
