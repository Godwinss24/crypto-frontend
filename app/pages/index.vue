<template>
<div class="w-full bg-white h-full">
  <div class="max-w-7xl mx-auto flex items-center justify-between py-6 px-6 lg:px-12">
    <!-- Logo -->
    <img src="~/assets/svgs/p-logo.svg" alt="Logo" class="h-10 w-auto" >

    <!-- Nav Links -->
    <nav class="hidden md:flex items-center gap-10 text-gray-700 font-medium text-base">
      <a href="#about" class="hover:text-black transition font-space">About Us</a>
      <a href="#services" class="hover:text-black transition font-space">Services</a>
      <a href="#usecases" class="hover:text-black transition font-space">Use Cases</a>
      <a href="#pricing" class="hover:text-black transition font-space">Pricing</a>
      <a href="#blog" class="hover:text-black transition font-space">Blog</a>
    </nav>

    <!-- CTA Button -->
    <button class="ml-6 bg-black text-white text-sm font-semibold py-3 px-6 rounded-xl hover:bg-gray-900 transition font-space">
      Request a Quote
    </button>
  </div>
  <div class="max-w-7xl mx-auto flex flex-col-reverse lg:flex-row items-center justify-between px-6 lg:px-12 py-16 gap-12">
  <!-- Text Content -->
  <div class="max-w-xl space-y-6">
    <h1 class="font-space font-semibold text-4xl md:text-5xl lg:text-6xl leading-tight text-gray-900">
      Navigating the <br >
      digital landscape <br >
      for success
    </h1>
    <p class="text-gray-600 text-base leading-relaxed">
      Our digital marketing agency helps businesses <br >
      grow and succeed online through a range of <br >
      services including SEO, PPC, social media marketing, <br >
      and content creation.
    </p>
    <button class="bg-black text-white text-sm font-semibold py-3 px-6 rounded-xl hover:bg-gray-900 transition font-space">
      Book a consultation
    </button>
  </div>

  <!-- Image -->
  <div class="w-full max-w-md lg:max-w-xl">
    <img src="~/assets/svgs/home-illus.svg" alt="Digital Marketing Illustration" class="w-full h-auto" >
  </div>


</div>
<section class="bg-white py-12 px-6 lg:px-12">
  <div class="max-w-7xl mx-auto text-center space-y-8">
    <!-- Optional Section Label -->
    <p class="text-gray-500 text-sm font-space uppercase tracking-wider font-semibold">
      Trusted by leading companies
    </p>

    <!-- Logos Container -->
    <div class="flex flex-wrap justify-center items-center gap-8 sm:gap-10 lg:gap-14">
      <img src="~/assets/svgs/Company logo (5).svg" alt="Company 1" class="h-10 w-auto" />
      <img src="~/assets/svgs/Company logo (4).svg" alt="Company 2" class="h-10 w-auto" />
      <img src="~/assets/svgs/Company logo (3).svg" alt="Company 3" class="h-10 w-auto" />
      <img src="~/assets/svgs/Company logo (2).svg" alt="Company 4" class="h-10 w-auto" />
      <img src="~/assets/svgs/Company logo (1).svg" alt="Company 5" class="h-10 w-auto" />
      <img src="~/assets/svgs/Company logo.svg" alt="Company 6" class="h-10 w-auto" />
    </div>
  </div>
</section>

<section class="bg-white py-16 px-6 lg:px-12">
  <div class=" md:flex max-w-5xl mx-auto text-left md:space-x-6 md:space-y-0 space-y-6 space-x-0 block bg-primary-500/10 p-1 lg:p-10 rounded-2xl">
    <div class="bg-primary inline-block rounded-xl p-1">
        <h2 class="font-space text-3xl md:text-4xl lg:text-5xl font-semibold text-gray-900 ">
      Services
    </h2>
    </div>
    <p class="font-space text-gray-700 text-base leading-relaxed text-[18px]">
      At our digital marketing agency, we offer a range of services to
      help businesses grow and succeed online. These services include:
    </p>
  </div>
</section>

<div class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-5xl px-6 md:px-0 mx-auto">
    <div class="flex bg-custom-gray border rounded-xl justify-between md:p-6 p-2 shadow-black " >
        <div class="flex flex-col ">
      <div>
        <div class="bg-primary rounded-[10px] text-[20px] font-semibold w-[150px] p-0.5"><h3 class=" font-space">Search engine</h3></div>
        <div class="bg-primary rounded-[10px] p-0.5 text-[20px] font-semibold w-[130px]"><h3 class=" font-space">optimization</h3></div>
      </div>

        <div class="flex space-x-2 md:mt-auto mt-6 items-center">
            <img src="~/assets/svgs/button-r.svg" class="w-10 h-10" />
            <p class="font-space">Learn More</p>
        </div>
     </div>

     <img  src="~/assets/svgs/service(1).svg" class="md:w-[220px] w-20 md:h-[220px] h-20" />
    </div>
    <div class="flex bg-primary border rounded-xl justify-between md:p-6 p-2 shadow-black " >
        <div class="flex flex-col ">
      <div>
        <div class="bg-white rounded-[10px] text-[20px] font-semibold w-[150px] p-0.5"><h3 class=" font-space">Pay-per-click</h3></div>
        <div class="bg-white rounded-[10px] p-0.5 text-[20px] font-semibold w-[130px]"><h3 class=" font-space">advertising</h3></div>
      </div>

        <div class="flex space-x-2 md:mt-auto mt-6 items-center">
            <img src="~/assets/svgs/button-r.svg" class="w-10 h-10" />
            <p class="font-space">Learn More</p>
        </div>
     </div>

     <img  src="~/assets/svgs/service(6).svg" class="md:w-[220px] w-20 md:h-[220px] h-20" />
    </div>
    <div class="flex bg-black border rounded-xl justify-between md:p-6 p-2 shadow-black " >
        <div class="flex flex-col ">
      <div>
        <div class="bg-white rounded-[10px] text-[20px] font-semibold w-[150px] p-0.5"><h3 class=" font-space">Social Media</h3></div>
        <div class="bg-white rounded-[10px] p-0.5 text-[20px] font-semibold w-[130px]"><h3 class=" font-space">Marketing</h3></div>
      </div>

        <div class="flex space-x-2 md:mt-auto mt-6 items-center">
            <img src="~/assets/svgs/button-r-light.svg" class="w-10 h-10" />
            <p class="font-space text-white">Learn More</p>
        </div>
     </div>

     <img  src="~/assets/svgs/service(5).svg" class="md:w-[220px] w-20 md:h-[220px] h-20" />
    </div>
    <div class="flex bg-custom-gray border rounded-xl justify-between md:p-6 p-2 shadow-black " >
        <div class="flex flex-col ">
      <div class="">
        <div class="bg-primary rounded-[10px] text-[20px] font-semibold inline-block  px-1.5"><h3 class=" font-space">Email</h3></div>
        <div class="bg-primary rounded-[10px] px-1.5 text-[20px] font-semibold"><h3 class=" font-space">Marketing</h3></div>
      </div>

        <div class="flex space-x-2 md:mt-auto mt-6 items-center">
            <img src="~/assets/svgs/button-r.svg" class="w-10 h-10" />
            <p class="font-space">Learn More</p>
        </div>
     </div>

     <img  src="~/assets/svgs/service(4).svg" class="md:w-[220px] w-20 md:h-[220px] h-20" />
    </div>
    <div class="flex bg-primary border rounded-xl justify-between md:p-6 p-2 shadow-black " >
        <div class="flex flex-col ">
      <div>
        <div class="bg-white rounded-[10px] text-[20px] font-semibold inline-block px-1.5"><h3 class=" font-space">Content</h3></div>
        <div class="bg-white rounded-[10px] px-1.5 text-[20px] font-semibold w-[130px]"><h3 class=" font-space">Creation</h3></div>
      </div>

        <div class="flex space-x-2 md:mt-auto mt-6 items-center">
            <img src="~/assets/svgs/button-r.svg" class="w-10 h-10" />
            <p class="font-space">Learn More</p>
        </div>
     </div>

     <img  src="~/assets/svgs/service(3).svg" class="md:w-[220px] w-20 md:h-[220px] h-20" />
    </div>
    <div class="flex bg-black border rounded-xl justify-between md:p-6 p-2 shadow-black " >
        <div class="flex flex-col ">
      <div>
        <div class="bg-primary rounded-[10px] text-[20px] font-semibold w-[150px] p-0.5"><h3 class=" font-space">Search engine</h3></div>
        <div class="bg-primary rounded-[10px] p-0.5 text-[20px] font-semibold w-[130px]"><h3 class=" font-space">optimization</h3></div>
      </div>

        <div class="flex space-x-2 md:mt-auto mt-6 items-center">
            <img src="~/assets/svgs/button-r-light.svg" class="w-10 h-10" />
            <p class="font-space text-white">Learn More</p>
        </div>
     </div>

     <img  src="~/assets/svgs/service(2).svg" class="md:w-[220px] w-20 md:h-[220px] h-20" />
    </div>
  
</div>

<section class="px-6 lg:px-12 mt-20">
  <div class="max-w-5xl mx-auto bg-custom-gray rounded-2xl p-8 flex flex-col-reverse lg:flex-row items-center justify-between gap-8">
    
    <!-- Text + Button -->
    <div class="flex flex-col justify-between space-y-6">
      <div>
        <h4 class="font-space font-semibold text-2xl text-gray-900">
          Let’s make things happen
        </h4>
        <p class="font-space text-base text-gray-700 leading-relaxed mt-2">
          Contact us today to learn more about how our digital <br />
          marketing services can help your business grow and <br />
          succeed online.
        </p>
      </div>

      <button class="bg-black text-white text-sm font-semibold py-3 px-6 rounded-xl hover:bg-gray-900 transition font-space w-max">
        Get your free proposal
      </button>
    </div>

    <!-- Image -->
    <img src="~/assets/svgs/boom.svg" alt="Boom graphic" class="w-[160px] h-[160px] md:w-[195px] md:h-[195px]" />
  </div>
</section>


</div>

</template>

