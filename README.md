<!-- Home - ZyraWearDesigns -->
<!DOCTYPE html>

<html lang="en"><head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<title>ZyraWearDesigns | Modern Luxury Streetwear</title>
<!-- Tailwind CSS v3 with Plugins -->
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<!-- Google Fonts for Minimalist Typography -->
<link href="https://fonts.googleapis.com" rel="preconnect"/>
<link crossorigin="" href="https://fonts.gstatic.com" rel="preconnect"/>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&amp;display=swap" rel="stylesheet"/>
<style data-purpose="global-typography">
    body {
      font-family: 'Inter', sans-serif;
      letter-spacing: -0.025em;
      background-color: #ffffff;
      color: #000000;
    }
    .kerning-wide {
      letter-spacing: 0.2em;
    }
  </style>
<style data-purpose="ui-elements">
    .product-card-hover {
      transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
    }
    .product-card-hover:hover {
      transform: translateY(-8px);
    }
    .btn-outline {
      border: 1px solid #000;
      transition: all 0.3s ease;
    }
    .btn-outline:hover {
      background-color: #000;
      color: #fff;
    }
  </style>
</head>
<body class="antialiased overflow-x-hidden">
<!-- BEGIN: Navigation -->
<nav class="fixed top-0 w-full z-50 bg-white/80 backdrop-blur-md border-b border-gray-100" data-purpose="main-nav">
<div class="max-w-7xl mx-auto px-6 h-20 flex items-center justify-between">
<div class="flex-1 flex justify-start space-x-8 text-sm font-medium uppercase tracking-widest hidden md:flex">
<a class="hover:opacity-50 transition-opacity" href="#">Shop</a>
<a class="hover:opacity-50 transition-opacity" href="#">Lookbook</a>
</div>
<div class="flex-shrink-0">
<h1 class="text-xl font-bold uppercase tracking-tighter">ZyraWearDesigns</h1>
</div>
<div class="flex-1 flex justify-end space-x-8 text-sm font-medium uppercase tracking-widest hidden md:flex">
<a class="hover:opacity-50 transition-opacity" href="#">Account</a>
<a class="hover:opacity-50 transition-opacity" href="#">Cart (0)</a>
</div>
<!-- Mobile Menu Button -->
<div class="md:hidden">
<svg class="h-6 w-6" fill="none" stroke="currentColor" viewbox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
<path d="M4 8h16M4 16h16" stroke-linecap="round" stroke-linejoin="round" stroke-width="2"></path>
</svg>
</div>
</div>
</nav>
<!-- END: Navigation -->
<!-- BEGIN: HeroSection -->
<main class="pt-20">
<section class="relative h-[90vh] flex items-center justify-center overflow-hidden" data-purpose="hero-banner">
<!-- Background Decorative Element (Subtle minimalism) -->
<div class="absolute inset-0 bg-[#fafafa] flex items-center justify-center">
<span class="text-[20vw] font-black text-gray-50 select-none">ZYRA</span>
</div>
<div class="relative z-10 text-center px-4">
<h2 class="text-6xl md:text-8xl font-bold tracking-tighter mb-4">ZyraWearDesigns</h2>
<p class="text-lg md:text-xl font-light kerning-wide uppercase text-gray-600 mb-10">Modern Style. Clean Design.</p>
<div class="flex flex-col md:flex-row gap-4 justify-center">
<a class="bg-black text-white px-10 py-4 text-sm font-medium uppercase tracking-widest hover:bg-gray-800 transition-colors" href="#featured">
            Shop New Arrivals
          </a>
<a class="btn-outline px-10 py-4 text-sm font-medium uppercase tracking-widest" href="#">
            The Collection
          </a>
</div>
</div>
</section>
<!-- END: HeroSection -->
<!-- BEGIN: FeaturedProducts -->
<section class="py-24 px-6 max-w-7xl mx-auto" data-purpose="featured-products" id="featured">
<div class="flex items-end justify-between mb-16">
<div>
<span class="text-xs font-bold uppercase tracking-widest text-gray-400">Curated Selection</span>
<h3 class="text-3xl font-bold tracking-tight mt-2">Featured Essentials</h3>
</div>
<a class="text-sm font-semibold border-b-2 border-black pb-1 hover:opacity-50 transition-opacity" href="#">View All</a>
</div>
<div class="grid grid-cols-1 md:grid-cols-3 gap-12">
<!-- Product 1: T-Shirt -->
<article class="product-card-hover group cursor-pointer" data-purpose="product-card">
<div class="aspect-[3/4] bg-gray-100 overflow-hidden mb-6 relative">
<img alt="Luxury minimalist t-shirt" class="w-full h-full object-cover" src="https://lh3.googleusercontent.com/aida-public/AB6AXuACS1vNoDDyoAucxKBYlL07uBXmk5R_9b9fheHjM-wFhEUHiOOzZJnKiK8izJJezwLgKyuSTYnaqdlq8c8AHU9CScuwnihAS7H2_ejfzfvfaAU6o_nIkkZZVWD-gGcb8IwN8LuoZySw2GWdXoQb1pAIlxFWLH2VNzR-mw1dltBqDIlUtazTd0b9ucG5rQYNIU4eaefhGk4Z9wBtNojS4R6vVD_cQsmY5ZiCJxOwWMovm2OrFH-CiQDB6XdTFNE7gfyrkWaWfhSubug"/>
<div class="absolute bottom-4 left-4">
<span class="bg-white text-[10px] font-bold uppercase tracking-widest px-3 py-1">New Drop</span>
</div>
</div>
<div class="flex justify-between items-start">
<div>
<h4 class="text-lg font-medium">Zyra Oversized Tee</h4>
<p class="text-sm text-gray-500 font-light mt-1">Premium Heavyweight Cotton</p>
</div>
<span class="font-semibold text-lg">$85</span>
</div>
</article>
<!-- Product 2: Hoodie -->
<article class="product-card-hover group cursor-pointer" data-purpose="product-card">
<div class="aspect-[3/4] bg-gray-100 overflow-hidden mb-6">
<img alt="Black minimalist hoodie" class="w-full h-full object-cover" src="https://lh3.googleusercontent.com/aida-public/AB6AXuAe1BtI3dqptvrLW7N-TferVewBV5wFG_kjrrZtkO2UgC865B-6ycEeA4CW9AWo-tLgncCwreUGAQ1X1KgUKsjOmhPlWT2Zvap9x3grtEPvAnIvq8FkmHxd6yIaknsEvFk-6mWg-ws1q85ZljH0aXkXCjVjYSfv52vJQVn5YDsu-mO9Ayq7QnC3eZFTFIJ_i0LdsX0yTNkSE1o5xSD9FsDv-QrF097mSsxfuAk-pasHmitbGkBjUChMUqdUe4qDvXskWGk6lI97gdI"/>
</div>
<div class="flex justify-between items-start">
<div>
<h4 class="text-lg font-medium">Monochrome Hoodie</h4>
<p class="text-sm text-gray-500 font-light mt-1">Structure Fit</p>
</div>
<span class="font-semibold text-lg">$160</span>
</div>
</article>
<!-- Product 3: Cap -->
<article class="product-card-hover group cursor-pointer" data-purpose="product-card">
<div class="aspect-[3/4] bg-gray-100 overflow-hidden mb-6">
<img alt="Designer streetwear cap" class="w-full h-full object-cover" src="https://lh3.googleusercontent.com/aida-public/AB6AXuBXGuKjCnx2mjwTHLmB5t5ardslczG4osJCZKFv6u66bfH0vIRWjr7Q8taELrzyB_-_m5vbZ-D9pSUWRvqGwv2qNWps18AMjQ5OdCNC4QkpsuaOu3qt3ojigSBmAjrTrBmDvNdUPhZY6VQKzlq4Bl_53sFiw03DHJ9zmW_Gwg_N4P0zyDbsd3E3tmeVXqaRmOdpZVgHwqjJW2cnDrrEOey1xuea5iIfY5sFKrUvX-uH_17ywjasu1QdV5oSzosWW5VaLge4Jk76mck"/>
</div>
<div class="flex justify-between items-start">
<div>
<h4 class="text-lg font-medium">Signature Panel Cap</h4>
<p class="text-sm text-gray-500 font-light mt-1">Brushed Twill</p>
</div>
<span class="font-semibold text-lg">$55</span>
</div>
</article>
</div>
</section>
<!-- END: FeaturedProducts -->
<!-- BEGIN: ValuesSection -->
<section class="bg-black text-white py-24" data-purpose="brand-values">
<div class="max-w-7xl mx-auto px-6 grid grid-cols-1 md:grid-cols-2 gap-20 items-center">
<div>
<h3 class="text-4xl md:text-5xl font-bold tracking-tight mb-8">Crafting the Future of Minimalist Apparel.</h3>
<p class="text-gray-400 text-lg font-light leading-relaxed mb-8">
            ZyraWearDesigns stands at the intersection of architectural structure and street culture. Our mission is to provide pieces that transcend trends through quality and intentional design.
          </p>
<ul class="space-y-4">
<li class="flex items-center space-x-4 border-l-2 border-white pl-6 py-2">
<span class="text-xs uppercase tracking-widest font-bold">Ethically Sourced</span>
</li>
<li class="flex items-center space-x-4 border-l-2 border-gray-700 pl-6 py-2">
<span class="text-xs uppercase tracking-widest font-bold text-gray-500">Premium Fabrics</span>
</li>
<li class="flex items-center space-x-4 border-l-2 border-gray-700 pl-6 py-2">
<span class="text-xs uppercase tracking-widest font-bold text-gray-500">Limited Runs</span>
</li>
</ul>
</div>
<div class="aspect-square bg-gray-900 overflow-hidden">
<img alt="Fabric detail shot" class="w-full h-full object-cover opacity-80" src="https://lh3.googleusercontent.com/aida-public/AB6AXuDgllev_Q4qyWv_WD4zXrFeFErfCmfquA4KbIJrdvfp55wfOdvv3SetulGivyhKxSEDea6x507a9nYyRV1CGDOjWPsWQEaIZ9j0lstEZQVR_zj_uDtvav1_hPWfaterOhGK3YxD2X28hSruzTPBEDypahG4iGKnlvUvg7acs5GNLxf7kppn48M6ow7a75F3uZSXSQOt3edmTBRR_9e0wvOQRMUjjK3fR9g99ElUtgMMQVgK-2Goe-GyjOfKYKXbEUYHmyIfEIAnves"/>
</div>
</div>
</section>
<!-- END: ValuesSection -->
<!-- BEGIN: Newsletter -->
<section class="py-24 px-6 border-b border-gray-100" data-purpose="newsletter">
<div class="max-w-2xl mx-auto text-center">
<h3 class="text-2xl font-bold uppercase tracking-widest mb-4">Join the Inner Circle</h3>
<p class="text-gray-500 font-light mb-10">Subscribe for early access to drops and exclusive content.</p>
<form class="flex flex-col md:flex-row gap-0 border border-black p-1">
<input class="flex-grow px-6 py-4 border-none focus:ring-0 text-sm tracking-widest uppercase" placeholder="ENTER YOUR EMAIL" type="email"/>
<button class="bg-black text-white px-10 py-4 text-xs font-bold uppercase tracking-widest hover:bg-gray-800 transition-colors" type="submit">
            Subscribe
          </button>
</form>
</div>
</section>
<!-- END: Newsletter -->
</main>
<!-- BEGIN: Footer -->
<footer class="py-20 px-6 bg-white" data-purpose="site-footer">
<div class="max-w-7xl mx-auto flex flex-col md:flex-row justify-between items-start gap-12">
<div class="max-w-xs">
<h4 class="text-xl font-black uppercase tracking-tighter mb-6">ZyraWearDesigns</h4>
<p class="text-xs text-gray-400 font-medium leading-loose uppercase tracking-widest">
          Redefining modern luxury through minimalist principles and high-end street culture.
        </p>
</div>
<div class="grid grid-cols-2 md:grid-cols-3 gap-16">
<div>
<h5 class="text-xs font-bold uppercase tracking-widest mb-6">Collections</h5>
<ul class="space-y-4 text-xs font-medium uppercase tracking-widest text-gray-500">
<li><a class="hover:text-black" href="#">All Items</a></li>
<li><a class="hover:text-black" href="#">Best Sellers</a></li>
<li><a class="hover:text-black" href="#">Accessories</a></li>
</ul>
</div>
<div>
<h5 class="text-xs font-bold uppercase tracking-widest mb-6">Support</h5>
<ul class="space-y-4 text-xs font-medium uppercase tracking-widest text-gray-500">
<li><a class="hover:text-black" href="#">Shipping</a></li>
<li><a class="hover:text-black" href="#">Returns</a></li>
<li><a class="hover:text-black" href="#">Contact</a></li>
</ul>
</div>
<div>
<h5 class="text-xs font-bold uppercase tracking-widest mb-6">Social</h5>
<ul class="space-y-4 text-xs font-medium uppercase tracking-widest text-gray-500">
<li><a class="hover:text-black" href="#">Instagram</a></li>
<li><a class="hover:text-black" href="#">Twitter</a></li>
<li><a class="hover:text-black" href="#">Pinterest</a></li>
</ul>
</div>
</div>
</div>
<div class="max-w-7xl mx-auto mt-20 pt-8 border-t border-gray-100 flex flex-col md:flex-row justify-between items-center gap-4">
<p class="text-[10px] font-bold uppercase tracking-widest text-gray-400">© 2023 ZyraWearDesigns. All Rights Reserved.</p>
<div class="flex space-x-6">
<span class="text-[10px] font-bold uppercase tracking-widest text-gray-400">Privacy Policy</span>
<span class="text-[10px] font-bold uppercase tracking-widest text-gray-400">Terms of Service</span>
</div>
</div>
</footer>
<!-- END: Footer -->
</body></html>

<!-- Shop - ZyraWearDesigns -->
<!DOCTYPE html>

<html lang="en"><head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<title>ZyraWearDesigns | Modern Luxury Streetwear</title>
<!-- Tailwind CSS v3 with Plugins -->
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<!-- Google Fonts for Minimalist Typography -->
<link href="https://fonts.googleapis.com" rel="preconnect"/>
<link crossorigin="" href="https://fonts.gstatic.com" rel="preconnect"/>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;800&amp;display=swap" rel="stylesheet"/>
<style data-purpose="typography">
    body {
      font-family: 'Inter', sans-serif;
      background-color: #ffffff;
      color: #000000;
      -webkit-font-smoothing: antialiased;
    }
    .brand-logo {
      letter-spacing: -0.05em;
    }
    .product-title {
      letter-spacing: 0.02em;
    }
  </style>
<style data-purpose="transitions">
    /* Smooth transition for hover effects on product cards */
    .product-card-image {
      transition: transform 0.6s cubic-bezier(0.16, 1, 0.3, 1);
    }
    .product-card:hover .product-card-image {
      transform: scale(1.05);
    }
    .btn-buy {
      transition: all 0.3s ease;
    }
  </style>
</head>
<body>
<!-- BEGIN: Navigation -->
<nav class="sticky top-0 z-50 bg-white/80 backdrop-blur-md border-b border-gray-100">
<div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
<div class="flex justify-between items-center h-20">
<!-- Logo -->
<div class="flex-shrink-0">
<a class="brand-logo text-2xl font-extrabold uppercase" href="#">ZyraWear<span class="font-light">Designs</span></a>
</div>
<!-- Desktop Menu -->
<div class="hidden md:flex space-x-12 items-center text-sm font-medium uppercase tracking-widest">
<a class="hover:text-gray-500" href="#">Shop All</a>
<a class="hover:text-gray-500" href="#">New Arrivals</a>
<a class="hover:text-gray-500" href="#">Collections</a>
<a class="hover:text-gray-500" href="#">Journal</a>
</div>
<!-- Icons -->
<div class="flex items-center space-x-6">
<button aria-label="Search" class="hover:opacity-70">
<svg class="w-5 h-5" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5"></path></svg>
</button>
<button aria-label="Cart" class="hover:opacity-70 relative">
<svg class="w-5 h-5" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path d="M16 11V7a4 4 0 00-8 0v4M5 9h14l1 12H4L5 9z" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5"></path></svg>
<span class="absolute -top-2 -right-2 bg-black text-white text-[10px] w-4 h-4 rounded-full flex items-center justify-center">0</span>
</button>
</div>
</div>
</div>
</nav>
<!-- END: Navigation -->
<main>
<!-- BEGIN: Page Header -->
<header class="py-16 md:py-24 px-4 bg-white">
<div class="max-w-7xl mx-auto text-center">
<h1 class="text-4xl md:text-6xl font-extrabold tracking-tighter mb-4 uppercase">Essential Series</h1>
<p class="text-gray-500 max-w-2xl mx-auto text-sm md:text-base tracking-wide leading-relaxed">
          Premium basics redefined for the modern aesthetic. Hand-crafted silhouettes using superior sustainable fabrics.
        </p>
</div>
</header>
<!-- END: Page Header -->
<!-- BEGIN: Filter Bar -->
<section class="border-y border-gray-100 py-6 mb-12" data-purpose="product-filters">
<div class="max-w-7xl mx-auto px-4 flex justify-between items-center text-xs font-bold uppercase tracking-widest">
<div class="flex space-x-8">
<button class="flex items-center space-x-2 border-b-2 border-black pb-1">All Items</button>
<button class="text-gray-400 hover:text-black transition-colors">T-Shirts</button>
<button class="text-gray-400 hover:text-black transition-colors">Hoodies</button>
<button class="text-gray-400 hover:text-black transition-colors">Caps</button>
</div>
<div class="hidden sm:flex items-center space-x-2">
<span>Sort By:</span>
<select class="border-none text-xs font-bold uppercase p-0 focus:ring-0 cursor-pointer">
<option>Featured</option>
<option>Newest</option>
<option>Price: Low-High</option>
</select>
</div>
</div>
</section>
<!-- END: Filter Bar -->
<!-- BEGIN: Product Grid -->
<section class="max-w-7xl mx-auto px-4 pb-24">
<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-x-8 gap-y-16">
<!-- Product Item 1: T-Shirt -->
<article class="product-card group cursor-pointer" data-purpose="product-card">
<div class="aspect-[3/4] overflow-hidden bg-gray-100 mb-6 relative">
<img alt="Heavyweight Oversized T-Shirt in Black" class="product-card-image w-full h-full object-cover" src="https://lh3.googleusercontent.com/aida-public/AB6AXuAEMpNyz34iJUJLJJRdq9iLiDZniyya47UgMqaELXN0QvkXQJ22pdfXvMCu0om2mIsQU5JbWWqm_pdPleQ-q-k59q28Y-qyoPMjuuDqgqGFy4BpI0sJRtCYJUAwVkekLWESNOlO5deABI0q8jbqnLQdxyWAdnvzuNcKDkOthCKPP0QcQj0yhnHk9Th37dgFfpnXfFaX9PNi3UZrVm7eRNPOIV3md-UXwfVtMQ5KaXJO8SBvIKV6N7pKE2oed6KeK1AnVYLqMKskiH0"/>
<div class="absolute bottom-4 left-4">
<span class="bg-white text-black px-3 py-1 text-[10px] font-bold uppercase">New Arrival</span>
</div>
</div>
<div class="flex justify-between items-start">
<div>
<h2 class="product-title text-sm font-semibold uppercase mb-1">Heavyweight Oversized Tee</h2>
<p class="text-xs text-gray-500 uppercase tracking-tighter">Jet Black / Organic Cotton</p>
</div>
<p class="font-bold text-sm">$65.00</p>
</div>
<button class="btn-buy mt-6 w-full py-4 bg-black text-white text-xs font-bold uppercase tracking-widest hover:bg-gray-800 focus:outline-none">Buy Now</button>
</article>
<!-- Product Item 2: Hoodie -->
<article class="product-card group cursor-pointer" data-purpose="product-card">
<div class="aspect-[3/4] overflow-hidden bg-gray-100 mb-6 relative">
<img alt="Signature Box Hoodie in Grey" class="product-card-image w-full h-full object-cover" src="https://lh3.googleusercontent.com/aida-public/AB6AXuCyYbUNjD9xp0BYCFdkbkxE_mRaXmOTRN1Y6gQYb3MXZOHQZBVc5uZqpHq98ZZ_ucJVZ5a2uIzJHhZE29WpnA6Zvj-sI3aaj0Bh6mhcx2pRWMdno1lgUX4x4NBsvkSs607fnDRY0sjC91fWllCLlK_xay31Y8LieU6O3qpj6wzvx5bLatyhUEr8laDPjCoA4baXG0yEVhevD5lc4VsZvX3a4X7Vxh28zmNrEadt8Y5dQEUog9Qs_sI4BxsQxzCpArkjji48cfsX0k8"/>
</div>
<div class="flex justify-between items-start">
<div>
<h2 class="product-title text-sm font-semibold uppercase mb-1">Signature Box Hoodie</h2>
<p class="text-xs text-gray-500 uppercase tracking-tighter">Concrete Grey / 500GSM</p>
</div>
<p class="font-bold text-sm">$120.00</p>
</div>
<button class="btn-buy mt-6 w-full py-4 bg-black text-white text-xs font-bold uppercase tracking-widest hover:bg-gray-800">Buy Now</button>
</article>
<!-- Product Item 3: Cap -->
<article class="product-card group cursor-pointer" data-purpose="product-card">
<div class="aspect-[3/4] overflow-hidden bg-gray-100 mb-6 relative">
<img alt="Minimalist Logo Cap" class="product-card-image w-full h-full object-cover" src="https://lh3.googleusercontent.com/aida-public/AB6AXuDzgUKO2N9YiHi-HzwJU7Sp8Gwor62j556FkpduBUD4Nu7shtw0eLfU7LlTWnmhLnkhYbomXm_n1r67b2hgMFzvxRZuXBI39m0SzlNuGymn5CwMpKemU3ZAhqdNm2Dsd9gC7e9J4S5dtwzSDP_pmDHRIC51Dkdtn0OorqmW__AeX-uQ3d9mPELtuHvCQBMcYMptwkgUwz-Jg-duKoU-L9HgEC21X4ybuppdMo0lkPVoi3z02x8nQy1C5SOGGyhKYYV-ThgTqOO3E6A"/>
</div>
<div class="flex justify-between items-start">
<div>
<h2 class="product-title text-sm font-semibold uppercase mb-1">Arch Logo Cap</h2>
<p class="text-xs text-gray-500 uppercase tracking-tighter">Sand / Structured Fit</p>
</div>
<p class="font-bold text-sm">$45.00</p>
</div>
<button class="btn-buy mt-6 w-full py-4 bg-black text-white text-xs font-bold uppercase tracking-widest hover:bg-gray-800">Buy Now</button>
</article>
<!-- Product Item 4: T-Shirt -->
<article class="product-card group cursor-pointer" data-purpose="product-card">
<div class="aspect-[3/4] overflow-hidden bg-gray-100 mb-6 relative">
<img alt="Limited Edition Graphic Tee" class="product-card-image w-full h-full object-cover" src="https://lh3.googleusercontent.com/aida-public/AB6AXuCXUj0ehmGXlBFEauOIDmrVKgL3TlpPXJquh0ROv091osCvtNIAbUbN2Kt_Q9EcD3gPpIm2tKq-jtQcZAI-tpaqmFOVorvrVo4jyfLOCXEi08FwlEckDRviInjmd7rOzwS6O2HbDJYx9HSk13rsU_O0_v2VhCrM44vNKQa5eGDkoCydk0KCDAhMm0SxmVdrqnuf-dj4rn2jrTvoINfibxns3pmpscBY9GaepyI2k4Rf72WaAH62s4v9xtD9xkOwIpNOEU9KqvIFby4"/>
<div class="absolute bottom-4 left-4">
<span class="bg-black text-white px-3 py-1 text-[10px] font-bold uppercase">Limited</span>
</div>
</div>
<div class="flex justify-between items-start">
<div>
<h2 class="product-title text-sm font-semibold uppercase mb-1">Studio Graphic Tee 01</h2>
<p class="text-xs text-gray-500 uppercase tracking-tighter">Optical White / Screenprint</p>
</div>
<p class="font-bold text-sm">$75.00</p>
</div>
<button class="btn-buy mt-6 w-full py-4 bg-black text-white text-xs font-bold uppercase tracking-widest hover:bg-gray-800">Buy Now</button>
</article>
<!-- Product Item 5: Hoodie -->
<article class="product-card group cursor-pointer" data-purpose="product-card">
<div class="aspect-[3/4] overflow-hidden bg-gray-100 mb-6 relative">
<img alt="Heavyweight Zip Hoodie" class="product-card-image w-full h-full object-cover" src="https://lh3.googleusercontent.com/aida-public/AB6AXuDVpVLd1GYT9ycjx8k6ZJ3XPdzkzUe_P8PipReKOni1E6Ywp8C95sOaoLeKHCX3XagsPVNXRsBcA7yg1najgxNM44Z7orPqguzbNK6K7AIJCL59-ACEPH3QEfVk9goi7Nx_oFWC4-tqMmShp8dkrqlTN5Ug9KLyY1PX9l9tQfCIV3jAi-7HMcCkMg5rBlsXNH5qicMipKfA6V_f4gdrZkLT0fWt8kVwW9o3YPAoGVK9oH5ww4b_yCky8vxi6-miJRydE68DW6p8aLM"/>
</div>
<div class="flex justify-between items-start">
<div>
<h2 class="product-title text-sm font-semibold uppercase mb-1">Heavyweight Zip Hoodie</h2>
<p class="text-xs text-gray-500 uppercase tracking-tighter">Anthracite / RiRi Zipper</p>
</div>
<p class="font-bold text-sm">$140.00</p>
</div>
<button class="btn-buy mt-6 w-full py-4 bg-black text-white text-xs font-bold uppercase tracking-widest hover:bg-gray-800">Buy Now</button>
</article>
<!-- Product Item 6: Cap -->
<article class="product-card group cursor-pointer" data-purpose="product-card">
<div class="aspect-[3/4] overflow-hidden bg-gray-100 mb-6 relative">
<img alt="Wool Blend Beanie" class="product-card-image w-full h-full object-cover" src="https://lh3.googleusercontent.com/aida-public/AB6AXuDdaHkLRLZNYrpY7J-L7OFpBYkFABXf-Xh-V3hNTiaiPzVY3NqyZPf-DheEkCGJ2qixqEipaM9Bh0hjI9EZ9g_w4Zsxw1aNoNML7H8KVbfNuh2bnERACW06wlNRp1Rf-fj-ryTieIXYOK1qtv1cj6Rswz0fK1_ZjCrn6Z_1gDp0q_j88feoawlE_b5fQoEOoNB4fHMaf29m5aBqli-_cP5OdcRTFJq2SXCy_BaBiiOyszVH2_j38ToENqw5tZCYtcikpzU0ulTbnHY"/>
</div>
<div class="flex justify-between items-start">
<div>
<h2 class="product-title text-sm font-semibold uppercase mb-1">Merino Wool Beanie</h2>
<p class="text-xs text-gray-500 uppercase tracking-tighter">Deep Navy / Rib Knit</p>
</div>
<p class="font-bold text-sm">$50.00</p>
</div>
<button class="btn-buy mt-6 w-full py-4 bg-black text-white text-xs font-bold uppercase tracking-widest hover:bg-gray-800">Buy Now</button>
</article>
</div>
</section>
<!-- END: Product Grid -->
</main>
<!-- BEGIN: Footer -->
<footer class="bg-black text-white py-20 px-4">
<div class="max-w-7xl mx-auto grid grid-cols-1 md:grid-cols-4 gap-12">
<div class="md:col-span-2">
<h3 class="text-2xl font-extrabold uppercase mb-6 tracking-tighter">ZyraWearDesigns</h3>
<p class="text-gray-400 text-sm max-w-sm mb-8 leading-relaxed">
          The convergence of minimalist luxury and streetwear culture. Designed in London, sourced globally, delivered to your door.
        </p>
<div class="flex space-x-6">
<a class="hover:text-gray-400 transition-colors uppercase text-[10px] font-bold tracking-widest" href="#">Instagram</a>
<a class="hover:text-gray-400 transition-colors uppercase text-[10px] font-bold tracking-widest" href="#">TikTok</a>
<a class="hover:text-gray-400 transition-colors uppercase text-[10px] font-bold tracking-widest" href="#">Twitter</a>
</div>
</div>
<div>
<h4 class="text-xs font-bold uppercase tracking-[0.2em] mb-6">Customer Service</h4>
<ul class="text-gray-400 text-xs space-y-4 uppercase tracking-widest">
<li><a class="hover:text-white transition-colors" href="#">Shipping &amp; Returns</a></li>
<li><a class="hover:text-white transition-colors" href="#">Size Guide</a></li>
<li><a class="hover:text-white transition-colors" href="#">Contact Us</a></li>
<li><a class="hover:text-white transition-colors" href="#">Care Instructions</a></li>
</ul>
</div>
<div>
<h4 class="text-xs font-bold uppercase tracking-[0.2em] mb-6">Join the Collective</h4>
<p class="text-gray-400 text-xs mb-4 uppercase tracking-widest">Early access and exclusive drops.</p>
<form class="flex border-b border-gray-700 pb-2">
<input class="bg-transparent border-none p-0 text-xs w-full focus:ring-0 placeholder:text-gray-700" placeholder="YOUR EMAIL" type="email"/>
<button class="text-[10px] font-bold uppercase tracking-widest ml-2" type="submit">Submit</button>
</form>
</div>
</div>
<div class="max-w-7xl mx-auto mt-20 pt-8 border-t border-gray-900 flex flex-col md:flex-row justify-between items-center">
<p class="text-[10px] text-gray-500 uppercase tracking-widest">© 2023 ZyraWearDesigns. All rights reserved.</p>
<div class="flex space-x-4 mt-4 md:mt-0 opacity-30 grayscale invert">
<img alt="Visa" src="https://lh3.googleusercontent.com/aida-public/AB6AXuAVbQEdsLoT1kGMnjXoT57FXE21sfsEidlRfRoNj3Wv6WXf-cUZ-oOXx6g__2LjI9vyOrgdGV7L6rLIKbIz1pzrOOMD_8yKs9c2zEd3WEMahuI8p52F_8BajqYZffmM8uHgcKumhZ2QUt1FqyI-QuUMPy_ab_w5TmbmY96geZYLerzFTY9_MicAK9WCnD0rsmyn2Wm0sZjAeLn0HZ5fQZonUfB9D00gkju0aTM01apJT0DrLYIO3HoEX8oJ6hZiryMxA8F4wKjJvHg"/>
<img alt="Mastercard" src="https://lh3.googleusercontent.com/aida-public/AB6AXuDscqRs7e9tO8fSxM0m39f0sPavoKRgSLEWpVxGxkALwireOimKEk9u5eewKDWXwacJklLd_e-9ny3fc_rEcnSRkIaSMi3QYJbVqrDAGrf8Z0v_genWe12oK_xAIHvdhzNomLNvqX1i2eKJGPOHsS3HDJtGaRgKJO-fJxIkgMUNOIqOKP5Sp9-l1g4LkGCx1GMR_Qn435TnQ1o_iirFAzOD6MPyr1VQ-AxOuZnOUyjo9axKnGKyxoC-bis2IKAioEEeI35jXV8YjQE"/>
<img alt="Amex" src="https://lh3.googleusercontent.com/aida-public/AB6AXuDi1X0JIsE4g4TSygj6kO0I3JhtgaUSBzLdAAIFCiKBPfWW6g5BheAlQIT4CLQFafN7-75EYpPyjIZjsOX4HBu1KSh063Yzf-SdNLrn5bkExb8ZNPxDh3JQ59zc7f8QrJR1ekxo5BP8WyMIlcqIawMW0xVQK47OutODurCgH1fQ7Rmz2tuVxAkml9_x4S3tZp5BA-ZcnggOCSIL-kiawurJ4dxUYnRUzjNlTzNssb4KyF5clszQlNi2HccIh40qIEOBJDm27d6mFcc"/>
</div>
</div>
</footer>
<!-- END: Footer -->
</body></html>

<!-- About - ZyraWearDesigns -->
<!DOCTYPE html>

<html lang="en"><head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<title>About | ZyraWearDesigns</title>
<!-- Tailwind CSS v3 with Plugins -->
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<!-- BEGIN: Custom Typography & Global Styles -->
<style data-purpose="typography">
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500&family=Playfair+Display:ital,wght@0,400;0,600;1,400&display=swap');

    body {
      font-family: 'Inter', sans-serif;
      background-color: #ffffff;
      color: #1a1a1a;
      -webkit-font-smoothing: antialiased;
    }

    .display-font {
      font-family: 'Playfair Display', serif;
    }

    .letter-spacing-wide {
      letter-spacing: 0.15em;
    }
  </style>
<!-- END: Custom Typography & Global Styles -->
<style data-purpose="layout-adjustments">
    /* Subtle transitions for hover effects */
    .nav-link {
      transition: opacity 0.3s ease;
    }
    .nav-link:hover {
      opacity: 0.6;
    }
    /* Section spacing for high-end feel */
    .section-padding {
      padding-top: 8rem;
      padding-bottom: 8rem;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">
<!-- BEGIN: Navigation -->
<nav class="fixed top-0 left-0 w-full bg-white/80 backdrop-blur-md z-50 border-b border-gray-50" data-purpose="main-navigation">
<div class="max-w-7xl mx-auto px-6 h-20 flex items-center justify-between">
<div class="text-xl font-medium letter-spacing-wide uppercase" data-purpose="brand-logo">
        ZyraWear<span class="font-light">Designs</span>
</div>
<!-- Desktop Menu -->
<div class="hidden md:flex space-x-12 text-xs uppercase tracking-[0.2em] font-medium">
<a class="nav-link" href="#">Collections</a>
<a class="nav-link border-b border-black pb-1" href="#">About</a>
<a class="nav-link" href="#">Editorial</a>
<a class="nav-link" href="#">Contact</a>
</div>
<!-- Mobile Menu Toggle (Simplified for static view) -->
<div class="md:hidden">
<button class="p-2" data-purpose="mobile-menu-trigger">
<svg class="w-6 h-6" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path d="M4 8h16M4 16h16" stroke-linecap="round" stroke-linejoin="round" stroke-width="1"></path></svg>
</button>
</div>
</div>
</nav>
<!-- END: Navigation -->
<!-- BEGIN: Main Content -->
<main class="flex-grow pt-20">
<!-- BEGIN: Hero Section -->
<section class="section-padding bg-white" data-purpose="hero-section">
<div class="max-w-7xl mx-auto px-6">
<div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
<div class="lg:col-span-7">
<h1 class="display-font text-5xl md:text-7xl lg:text-8xl leading-tight mb-8">
              The Art of <br/><span class="italic">Quiet Luxury</span>
</h1>
</div>
<div class="lg:col-span-5 flex justify-end">
<!-- Decorative image element for minimalist aesthetic -->
<div class="w-full max-w-sm aspect-[3/4] overflow-hidden bg-gray-100">
<img alt="Minimalist fashion piece" class="w-full h-full object-cover grayscale hover:grayscale-0 transition-all duration-700" src="https://lh3.googleusercontent.com/aida-public/AB6AXuBcoUqgmzdjgNxJZAA0cZhILfN7g0Yklkf8AxlOpyHA8j-Xb7H26c0_YwYtWWxmDO-NTGJQbxy5MadIc-4GEVq-0OZ2LgtHsqTsKYkGM2PbHl0RZizdFiotdHI1lCZU6SACGVP440SD3cf8NWJKyd54C3YTwrEHzSAfgMcU6bA3uRIFMZ2pyQrf5PZ6UxzVTrbhHaXk-74JbDpen5oAylxLIS2JDUuVpi50VoHGpulGi7YQoIJ6hlgFHTkgdU6-bVhiENg22P6Uv7E"/>
</div>
</div>
</div>
</div>
</section>
<!-- END: Hero Section -->
<!-- BEGIN: About Content -->
<section class="section-padding bg-gray-50/50" data-purpose="brand-story-section">
<div class="max-w-4xl mx-auto px-6">
<div class="space-y-12">
<!-- Main Statement -->
<div class="border-l border-black pl-8 md:pl-16">
<p class="text-2xl md:text-3xl font-light leading-relaxed text-gray-800">
              ZyraWearDesigns is a modern fashion brand focused on <span class="font-medium text-black">clean design</span>, <span class="font-medium text-black">quality materials</span>, and <span class="font-medium text-black">confident everyday style</span>.
            </p>
</div>
<!-- Secondary Narrative -->
<div class="grid grid-cols-1 md:grid-cols-2 gap-12 pt-12">
<div>
<p class="text-sm uppercase tracking-widest text-gray-400 mb-4">Our Philosophy</p>
<p class="text-lg text-gray-600 leading-loose">
                We believe that true style doesn't need to shout. Our collections are built on the foundation of architectural silhouettes and a monochrome palette that transcends seasonal trends.
              </p>
</div>
<div>
<p class="text-sm uppercase tracking-widest text-gray-400 mb-4">Our Commitment</p>
<p class="text-lg text-gray-600 leading-loose">
                Every stitch is considered. Every fabric is sourced responsibly. We create garments that feel as good as they look, empowering the wearer through precision tailoring and comfort.
              </p>
</div>
</div>
</div>
</div>
</section>
<!-- END: About Content -->
<!-- BEGIN: Vision Grid -->
<section class="section-padding bg-white" data-purpose="vision-gallery">
<div class="max-w-7xl mx-auto px-6">
<div class="grid grid-cols-1 md:grid-cols-3 gap-4">
<div class="aspect-[4/5] bg-gray-100 overflow-hidden">
<img alt="Fabric texture" class="w-full h-full object-cover" src="https://lh3.googleusercontent.com/aida-public/AB6AXuCCaVqSkaLavsFJOWlw4w4DxeLcHISyclMxSKUzP0ou4-I51fc_tb4lKmE1fRPCx3M9DmCI39aHaArQhU3GaVQIMZO8skTLtmvkYKSU_BXAdTZWjBmzKr7tqvONvIviOwE2oS7Ql49BqyMDZIhPb2oOOI1pyoNCPes5E7eZ61NVZfNsi_OdsfClZcKmqbbLspMxuJJK2Qt298B3mv7qdgiFXNzs8f8M3R1_bC3MVQBnF-wd2wkTvrLkBhUEcqH1Kbm5tUXVC5Pt42w"/>
</div>
<div class="aspect-[4/5] bg-gray-100 overflow-hidden mt-8 md:mt-24">
<img alt="Garment detail" class="w-full h-full object-cover" src="https://lh3.googleusercontent.com/aida-public/AB6AXuB_EjVJ2uFXCv4ZlYbTiSr6OjxB1msogXFCsbtOF0k6Rw_INyOwu11iFrjZ-pusKFYI4VB66EnuXV_MJC7lHthSQfXP-odmIlof-9r63YNC7O7DEZONoryqe50z8LoPs4MnUxRVovzRrmOrnZNb2TvkSvd1rIDTUf98DQGYiU1J4Ze89skXtpyApoIGFjEi1SBdy_2KQNfx7bLTyuhdNgZv-0bNw_BjguCmH9nyo-GjEhL2rhhcQd0_qZ6ot2Je7SMQZg_lICjYAGo"/>
</div>
<div class="aspect-[4/5] bg-gray-100 overflow-hidden">
<img alt="Architectural form" class="w-full h-full object-cover" src="https://lh3.googleusercontent.com/aida-public/AB6AXuDgwvRD5fnlbeIDBAhrmzClkQGMiVVXOvvGrD-WDdEUk1YW7h9l67U2dqE4_AqCJuZKcqtfbektWioc2cVuMc3-ekYxdZ0uAPIViLGrj-W5MIM4IsEFO6YYxq8yXqSOsLGCOftc-42MgfvBbkYNAclj0lOBlziUnOibIeaZw-Nzm63wpFzENdqHc-qUlpkmAQB75QpZ2Ic-B_Lc7a8ZImqzGxal5QqzEGemRs6MHupyw5yihYCPuWt2zP7GhqElSEiX9r22mqVilYA"/>
</div>
</div>
</div>
</section>
<!-- END: Vision Grid -->
</main>
<!-- END: Main Content -->
<!-- BEGIN: Footer -->
<footer class="bg-white border-t border-gray-100 py-16" data-purpose="site-footer">
<div class="max-w-7xl mx-auto px-6">
<div class="flex flex-col md:flex-row justify-between items-center space-y-8 md:space-y-0">
<div class="text-xs tracking-widest uppercase text-gray-400">
          © 2023 ZyraWearDesigns. All Rights Reserved.
        </div>
<div class="flex space-x-8 text-xs tracking-widest uppercase">
<a class="hover:text-black text-gray-500 transition-colors" href="#">Instagram</a>
<a class="hover:text-black text-gray-500 transition-colors" href="#">Pinterest</a>
<a class="hover:text-black text-gray-500 transition-colors" href="#">LinkedIn</a>
</div>
<div class="text-xs tracking-widest uppercase text-gray-400">
          Sustainability Report
        </div>
</div>
</div>
</footer>
<!-- END: Footer -->
</body></html>

<!-- FAQ - ZyraWearDesigns -->
<!DOCTYPE html>

<html lang="en"><head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<title>FAQ | ZyraWearDesigns</title>
<!-- Tailwind CSS v3 CDN -->
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<!-- Google Fonts: Inter for a modern, minimalist look -->
<link href="https://fonts.googleapis.com" rel="preconnect"/>
<link crossorigin="" href="https://fonts.gstatic.com" rel="preconnect"/>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&amp;display=swap" rel="stylesheet"/>
<style data-purpose="typography">
    body {
      font-family: 'Inter', sans-serif;
      background-color: #ffffff;
      color: #000000;
      scroll-behavior: smooth;
    }
    .letter-spacing-wide {
      letter-spacing: 0.1em;
    }
  </style>
<style data-purpose="animations">
    /* Custom transition for accordion content */
    .faq-content {
      max-height: 0;
      overflow: hidden;
      transition: max-height 0.3s ease-out, padding 0.3s ease;
    }
    .faq-item.active .faq-content {
      max-height: 500px; /* Arbitrary large height */
      padding-bottom: 1.5rem;
    }
    .faq-item .icon {
      transition: transform 0.3s ease;
    }
    .faq-item.active .icon {
      transform: rotate(45deg);
    }
  </style>
</head>
<body class="bg-white text-black antialiased">
<!-- BEGIN: MainHeader -->
<header class="border-b border-gray-100 sticky top-0 bg-white z-50" data-purpose="navigation-header">
<nav class="max-w-7xl mx-auto px-6 h-20 flex items-center justify-between">
<div class="flex-shrink-0">
<h1 class="text-2xl font-semibold tracking-tighter uppercase letter-spacing-wide">ZyraWearDesigns</h1>
</div>
<div class="hidden md:flex space-x-8 text-xs uppercase font-medium tracking-widest">
<a class="hover:text-gray-500 transition" href="#">Collections</a>
<a class="hover:text-gray-500 transition" href="#">Archive</a>
<a class="hover:text-gray-500 transition" href="#">About</a>
<a class="hover:text-gray-500 transition border-b border-black pb-1" href="#">Support</a>
</div>
<div class="flex space-x-6 items-center">
<button class="hover:opacity-70 transition">
<svg class="w-5 h-5" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5"></path></svg>
</button>
<button class="hover:opacity-70 transition">
<svg class="w-5 h-5" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path d="M16 11V7a4 4 0 00-8 0v4M5 9h14l1 12H4L5 9z" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5"></path></svg>
</button>
</div>
</nav>
</header>
<!-- END: MainHeader -->
<!-- BEGIN: HeroSection -->
<section class="py-20 px-6 border-b border-gray-50" data-purpose="faq-hero">
<div class="max-w-3xl mx-auto text-center">
<h2 class="text-xs uppercase tracking-[0.3em] font-medium text-gray-400 mb-4">Customer Care</h2>
<h3 class="text-4xl md:text-5xl font-light tracking-tight mb-6">Frequently Asked Questions</h3>
<p class="text-gray-500 font-light max-w-lg mx-auto leading-relaxed">
        Our concierge team is here to assist you. Find answers to our most commonly asked questions regarding our artisan streetwear and shipping policies.
      </p>
</div>
</section>
<!-- END: HeroSection -->
<!-- BEGIN: FAQSection -->
<main class="max-w-3xl mx-auto px-6 py-16" data-purpose="faq-list-container">
<!-- Category: Orders & Shipping -->
<div class="mb-12">
<h4 class="text-xs uppercase tracking-widest font-bold mb-8 border-b border-black pb-2 inline-block">Orders &amp; Shipping</h4>
<div class="space-y-2">
<!-- FAQ Item 1 -->
<div class="faq-item border-b border-gray-100 group cursor-pointer" onclick="toggleFaq(this)">
<div class="flex justify-between items-center py-6">
<span class="text-lg font-light">What is the delivery window for bespoke pieces?</span>
<span class="icon text-2xl font-light">+</span>
</div>
<div class="faq-content text-gray-500 font-light leading-relaxed">
            Due to the handcrafted nature of our ZyraWear collections, bespoke items typically ship within 14–21 business days. Signature collections ship within 3–5 business days via express courier.
          </div>
</div>
<!-- FAQ Item 2 -->
<div class="faq-item border-b border-gray-100 group cursor-pointer" onclick="toggleFaq(this)">
<div class="flex justify-between items-center py-6">
<span class="text-lg font-light">Do you offer worldwide white-glove shipping?</span>
<span class="icon text-2xl font-light">+</span>
</div>
<div class="faq-content text-gray-500 font-light leading-relaxed">
            Yes, ZyraWearDesigns ships globally. All international orders are shipped via DHL Express or FedEx International Priority to ensure the highest security and speed for your luxury items.
          </div>
</div>
</div>
</div>
<!-- Category: Returns & Sizing -->
<div class="mb-12">
<h4 class="text-xs uppercase tracking-widest font-bold mb-8 border-b border-black pb-2 inline-block">Returns &amp; Sizing</h4>
<div class="space-y-2">
<!-- FAQ Item 3 -->
<div class="faq-item border-b border-gray-100 group cursor-pointer" onclick="toggleFaq(this)">
<div class="flex justify-between items-center py-6">
<span class="text-lg font-light">What is your return policy for limited drops?</span>
<span class="icon text-2xl font-light">+</span>
</div>
<div class="faq-content text-gray-500 font-light leading-relaxed">
            Limited drop items are eligible for exchange or store credit only, provided they are in original condition with security tags intact. Bespoke "1 of 1" items are final sale.
          </div>
</div>
<!-- FAQ Item 4 -->
<div class="faq-item border-b border-gray-100 group cursor-pointer" onclick="toggleFaq(this)">
<div class="flex justify-between items-center py-6">
<span class="text-lg font-light">How do I find my fit for oversized silhouettes?</span>
<span class="icon text-2xl font-light">+</span>
</div>
<div class="faq-content text-gray-500 font-light leading-relaxed">
            Our luxury streetwear often features a signature oversized cut. We recommend sizing down for a more traditional fit or staying true to size for the intended Zyra aesthetic. Consult our detailed size guide on each product page.
          </div>
</div>
</div>
</div>
<!-- Category: Sustainability -->
<div class="mb-12">
<h4 class="text-xs uppercase tracking-widest font-bold mb-8 border-b border-black pb-2 inline-block">Ethos &amp; Care</h4>
<div class="space-y-2">
<!-- FAQ Item 5 -->
<div class="faq-item border-b border-gray-100 group cursor-pointer" onclick="toggleFaq(this)">
<div class="flex justify-between items-center py-6">
<span class="text-lg font-light">How should I care for my Zyra garments?</span>
<span class="icon text-2xl font-light">+</span>
</div>
<div class="faq-content text-gray-500 font-light leading-relaxed">
            To preserve the integrity of high-grade fabrics and screen prints, we recommend professional dry cleaning or hand-washing in cold water. Always air dry away from direct sunlight.
          </div>
</div>
</div>
</div>
</main>
<!-- END: FAQSection -->
<!-- BEGIN: ContactCTA -->
<section class="bg-gray-50 py-20 px-6 text-center" data-purpose="contact-cta">
<div class="max-w-xl mx-auto">
<h5 class="text-xl font-light mb-4">Still have questions?</h5>
<p class="text-gray-500 mb-8 font-light">Reach out to our concierge team for personalized assistance.</p>
<a class="inline-block border border-black px-10 py-4 text-xs uppercase tracking-widest hover:bg-black hover:text-white transition-all duration-300" href="mailto:concierge@zyrawear.com">
        Contact Concierge
      </a>
</div>
</section>
<!-- END: ContactCTA -->
<!-- BEGIN: Footer -->
<footer class="py-12 px-6 border-t border-gray-100">
<div class="max-w-7xl mx-auto flex flex-col md:flex-row justify-between items-center space-y-6 md:space-y-0">
<div class="text-[10px] uppercase tracking-widest text-gray-400">
        © 2023 ZyraWearDesigns. All Rights Reserved.
      </div>
<div class="flex space-x-8 text-[10px] uppercase tracking-widest">
<a class="hover:text-black text-gray-500 transition" href="#">Privacy Policy</a>
<a class="hover:text-black text-gray-500 transition" href="#">Terms of Service</a>
<a class="hover:text-black text-gray-500 transition" href="#">Instagram</a>
</div>
</div>
</footer>
<!-- END: Footer -->
<script data-purpose="faq-logic">
    /**
     * Toggles the 'active' class on a FAQ item to show/hide the answer.
     * @param {HTMLElement} element - The faq-item element clicked.
     */
    function toggleFaq(element) {
      // Find if this item is already active
      const isActive = element.classList.contains('active');
      
      // Close all other FAQ items for a clean accordion effect
      const allItems = document.querySelectorAll('.faq-item');
      allItems.forEach(item => {
        item.classList.remove('active');
      });

      // If it wasn't active, open it
      if (!isActive) {
        element.classList.add('active');
      }
    }
  </script>
</body></html>

<!-- Contact - ZyraWearDesigns -->
<!DOCTYPE html>

<html lang="en"><head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<title>Contact Us | ZyraWearDesigns</title>
<!-- Tailwind CSS CDN with Plugins -->
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<!-- BEGIN: Custom Font & Config -->
<style data-purpose="typography">
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&family=Playfair+Display:ital,wght@0,400;0,700;1,400&display=swap');
    
    body {
      font-family: 'Inter', sans-serif;
      -webkit-font-smoothing: antialiased;
    }
    
    h1, h2, .brand-logo {
      font-family: 'Playfair Display', serif;
    }
  </style>
<script data-purpose="tailwind-config">
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            brand: {
              black: '#000000',
              white: '#FFFFFF',
              gray: '#F5F5F5',
              border: '#E5E5E5'
            }
          },
          letterSpacing: {
            widest: '.2em',
          }
        }
      }
    }
  </script>
<!-- END: Custom Font & Config -->
</head>
<body class="bg-brand-white text-brand-black min-h-screen flex flex-col">
<!-- BEGIN: Navigation -->
<header class="border-b border-brand-border py-8 px-6 md:px-12 sticky top-0 bg-white/90 backdrop-blur-sm z-50">
<nav class="max-w-7xl mx-auto flex justify-between items-center" data-purpose="main-nav">
<div class="brand-logo text-2xl tracking-widest font-bold">
        ZYRAWEARDESIGNS
      </div>
<div class="hidden md:flex space-x-12 text-xs uppercase tracking-widest">
<a class="hover:opacity-50 transition-opacity" href="#">Collections</a>
<a class="hover:opacity-50 transition-opacity" href="#">Journal</a>
<a class="hover:opacity-50 transition-opacity font-bold underline underline-offset-8" href="#">Contact</a>
</div>
<div class="flex space-x-6">
<button class="hover:opacity-50 transition-opacity">
<svg class="w-5 h-5" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5"></path></svg>
</button>
<button class="hover:opacity-50 transition-opacity">
<svg class="w-5 h-5" fill="none" stroke="currentColor" viewbox="0 0 24 24"><path d="M16 11V7a4 4 0 00-8 0v4M5 9h14l1 12H4L5 9z" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5"></path></svg>
</button>
</div>
</nav>
</header>
<!-- END: Navigation -->
<!-- BEGIN: Hero Section -->
<main class="flex-grow">
<section class="max-w-7xl mx-auto px-6 md:px-12 pt-16 pb-12 md:pt-24 md:pb-20 text-center">
<h1 class="text-4xl md:text-6xl font-light mb-6">Connect with Zyra</h1>
<p class="text-sm md:text-base text-gray-500 max-w-xl mx-auto leading-relaxed">
        Whether you have a question about our latest collection, a bespoke request, or just want to share your experience, we'd love to hear from you.
      </p>
</section>
<!-- END: Hero Section -->
<!-- BEGIN: Contact Section -->
<section class="max-w-7xl mx-auto px-6 md:px-12 pb-24 grid grid-cols-1 lg:grid-cols-2 gap-20">
<!-- BEGIN: Contact Details -->
<div class="space-y-12 order-2 lg:order-1" data-purpose="brand-details">
<div>
<h2 class="text-xl mb-4 tracking-wide">Customer Care</h2>
<p class="text-gray-600 text-sm leading-7">
            Available Monday to Friday, 9:00 AM — 6:00 PM CET.<br/>
            Email: <a class="underline hover:opacity-70 transition-opacity" href="mailto:care@zyrawear.com">care@zyrawear.com</a><br/>
            Tel: +44 (0) 20 7946 0123
          </p>
</div>
<div>
<h2 class="text-xl mb-4 tracking-wide">Visit Our Studio</h2>
<p class="text-gray-600 text-sm leading-7">
            ZyraWear Flagship &amp; Creative Studio<br/>
            12 Savile Row, Mayfair<br/>
            London W1S 3PQ, UK
          </p>
</div>
<div>
<h2 class="text-xl mb-4 tracking-wide">Press &amp; Partnerships</h2>
<p class="text-gray-600 text-sm leading-7">
            For editorial and brand collaboration inquiries:<br/>
<a class="underline hover:opacity-70 transition-opacity" href="mailto:press@zyrawear.com">press@zyrawear.com</a>
</p>
</div>
<div class="flex space-x-8 pt-4">
<a class="text-xs uppercase tracking-widest border-b border-transparent hover:border-black transition-all" href="#">Instagram</a>
<a class="text-xs uppercase tracking-widest border-b border-transparent hover:border-black transition-all" href="#">Pinterest</a>
<a class="text-xs uppercase tracking-widest border-b border-transparent hover:border-black transition-all" href="#">Twitter</a>
</div>
</div>
<!-- END: Contact Details -->
<!-- BEGIN: Form Section -->
<div class="bg-brand-gray p-8 md:p-12 order-1 lg:order-2" data-purpose="contact-form-container">
<form action="#" class="space-y-8" method="POST">
<div class="grid grid-cols-1 md:grid-cols-2 gap-8">
<div class="space-y-2">
<label class="text-xs uppercase tracking-widest font-medium" for="first-name">First Name</label>
<input class="w-full bg-transparent border-0 border-b border-black/20 focus:ring-0 focus:border-black transition-colors px-0 py-2" id="first-name" name="first-name" required="" type="text"/>
</div>
<div class="space-y-2">
<label class="text-xs uppercase tracking-widest font-medium" for="last-name">Last Name</label>
<input class="w-full bg-transparent border-0 border-b border-black/20 focus:ring-0 focus:border-black transition-colors px-0 py-2" id="last-name" name="last-name" required="" type="text"/>
</div>
</div>
<div class="space-y-2">
<label class="text-xs uppercase tracking-widest font-medium" for="email">Email Address</label>
<input class="w-full bg-transparent border-0 border-b border-black/20 focus:ring-0 focus:border-black transition-colors px-0 py-2" id="email" name="email" required="" type="email"/>
</div>
<div class="space-y-2">
<label class="text-xs uppercase tracking-widest font-medium" for="subject">Subject</label>
<select class="w-full bg-transparent border-0 border-b border-black/20 focus:ring-0 focus:border-black transition-colors px-0 py-2" id="subject" name="subject">
<option value="general">General Inquiry</option>
<option value="order">Order Support</option>
<option value="returns">Returns &amp; Exchanges</option>
<option value="press">Press &amp; Media</option>
</select>
</div>
<div class="space-y-2">
<label class="text-xs uppercase tracking-widest font-medium" for="message">Message</label>
<textarea class="w-full bg-transparent border-0 border-b border-black/20 focus:ring-0 focus:border-black transition-colors px-0 py-2 resize-none" id="message" name="message" required="" rows="4"></textarea>
</div>
<button class="w-full bg-brand-black text-brand-white text-xs uppercase tracking-widest py-5 px-8 hover:bg-neutral-800 transition-colors duration-300 mt-4" type="submit">
            Send Inquiry
          </button>
</form>
</div>
<!-- END: Form Section -->
</section>
</main>
<!-- END: Contact Section -->
<!-- BEGIN: Footer -->
<footer class="border-t border-brand-border py-12 px-6 md:px-12">
<div class="max-w-7xl mx-auto flex flex-col md:flex-row justify-between items-center space-y-6 md:space-y-0">
<div class="text-[10px] uppercase tracking-widest text-gray-400">
        © 2024 ZyraWearDesigns. All rights reserved.
      </div>
<div class="flex space-x-8 text-[10px] uppercase tracking-widest text-gray-400">
<a class="hover:text-black transition-colors" href="#">Privacy Policy</a>
<a class="hover:text-black transition-colors" href="#">Terms of Service</a>
<a class="hover:text-black transition-colors" href="#">Shipping &amp; Returns</a>
</div>
</div>
</footer>
<!-- END: Footer -->
</body></html>
