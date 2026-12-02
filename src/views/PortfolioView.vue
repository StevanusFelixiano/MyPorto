<template>
  <div class="px-5 py-5 md:px-12 md:py-10 text-left text-amber-50 mx-3">
    <article data-page="about">
      <header>
        <transition name="fade-slide" mode="out-in">
          <div :key="activeTab"
            class="text-2xl font-bold text-white mb-10 fadein-bot title-section flex items-center justify-center flex-col">
            <h4>{{ headerTitle }}</h4>
            <h4 class="text-base font-normal text-transparent bg-clip-text bg-gradient-to-r from-slate-100 to-blue-300">
              {{ headerSubtitle }}</h4>
          </div>
        </transition>
        <div class="tabs flex justify-center gap-4 mb-8">
          <button @click="switchTabWithLoading(1)" :class="{ 'active-tab': activeTab === 1 }">
            Projects
          </button>
          <button @click="switchTabWithLoading(2)" :class="{ 'active-tab': activeTab === 2 }">
            Certificates
          </button>
        </div>

      </header>
      <section>
        <div v-if="activeTab === 1">
          <div
            class="grid grid-cols-1 gap-4 pb-32 md:grid-cols-3 md:gap-3 xl:grid-cols-3 xl:gap-3 2xl:gap-5 fade-zoom-in">
            <div v-for="item in items" :key="item.id">
              <div
                class="item-card flex flex-col items-center gap-2 rounded bg-[#1e1e1f] hover:bg-[#282828] border border-[#383838] rounded-xl text-amber-50 md:gap-3 px-5 py-5 lg:px-5 ">
                <div class="flex h-12 w-12 items-center justify-center p-0 h-full w-full lg:p-0 zoom-in">
                  <img alt="HTML" loading="lazy" decoding="async" data-nimg="1"
                    class="drop-shadow-xl rounded rounded-xl" :src="getImageUrlPng(item.imageUrl)">
                </div>
                <div class="w-full flex flex-col gap-2 items-center text-sm md:text-base lg:text-lg">
                  <div class="title-text font-medium text-secondary">{{ item.name }}</div>
                  <div class="w-full text-left text-[10px] text-[#c1c1c1] md:text-xs lg:text-sm">{{ item.status }}</div>
                  <div class="w-full mt-4 text-normal text-sm text-left text-blue-200">{{ item.tech }}</div>
                  <div class="w-full flex justify-end">
                    <div class="flex cursor-pointer items-end gap-2 text-primary">
                      <a v-if="item.github !== 'null'" :href="item.github" target="_blank" rel="noreferrer"
                        title="View github repository" class="transition-all hover:text-accent">
                        <svg stroke="currentColor" fill="none" stroke-width="2" viewBox="0 0 24 24"
                          stroke-linecap="round" stroke-linejoin="round" height="16" width="16"
                          xmlns="http://www.w3.org/2000/svg">
                          <path
                            d="M9 19c-5 1.5-5-2.5-7-3m14 6v-3.87a3.37 3.37 0 0 0-.94-2.61c3.14-.35 6.44-1.54 6.44-7A5.44 5.44 0 0 0 20 4.77 5.07 5.07 0 0 0 19.91 1S18.73.65 16 2.48a13.38 13.38 0 0 0-7 0C6.27.65 5.09 1 5.09 1A5.07 5.07 0 0 0 5 4.77a5.44 5.44 0 0 0-1.5 3.78c0 5.42 3.3 6.61 6.44 7A3.37 3.37 0 0 0 9 18.13V22">
                          </path>
                        </svg>
                      </a>
                      <a v-if="item.drive" :href="item.drive" target="_blank" rel="noreferrer"
                        title="View project files" class="transition-all hover:text-accent">
                        <svg stroke="currentColor" fill="none" stroke-width="2" viewBox="0 0 24 24"
                          stroke-linecap="round" stroke-linejoin="round" height="18" width="18"
                          xmlns="http://www.w3.org/2000/svg">
                          <path d="M22 19a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h5l2 3h9a2 2 0 0 1 2 2z"></path>
                        </svg>
                      </a>
                      <a v-if="item.demo !== 'null'" :href="item.demo" target="_blank" rel="noreferrer"
                        title="View finished project" class="transition-all hover:text-accent">
                        <svg stroke="currentColor" fill="none" stroke-width="2" viewBox="0 0 24 24"
                          stroke-linecap="round" stroke-linejoin="round" height="18" width="18"
                          xmlns="http://www.w3.org/2000/svg">
                          <path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"></path>
                          <polyline points="15 3 21 3 21 9"></polyline>
                          <line x1="10" y1="14" x2="21" y2="3"></line>
                        </svg>
                      </a>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
        <div v-if="activeTab === 2">
          <div
            class="grid grid-cols-1 gap-4 pb-32 md:grid-cols-3 md:gap-3 xl:grid-cols-3 xl:gap-3 2xl:gap-5 fade-zoom-in">
            <div v-for="certificate in certificates" :key="certificate.id">
              <div
                class="item-card flex flex-col items-center gap-2 rounded bg-[#1e1e1f] hover:bg-[#282828] border border-[#383838] rounded-xl text-amber-50 md:gap-3 px-5 py-5 lg:px-5 ">
                <div class="flex h-12 w-12 items-center justify-center p-0 h-full w-full lg:p-0 zoom-in">
                  <img alt="HTML" loading="lazy" decoding="async" data-nimg="1"
                    class="drop-shadow-xl rounded rounded-xl" :src="getImageUrl(certificate.imageUrl)">
                </div>
                <div class="w-full flex flex-col gap-2 items-start text-sm md:text-base lg:text-lg">
                  <div class="title-text font-medium text-secondary">{{ certificate.name }}</div>
                  <div class="w-full text-left text-[10px] text-[#c1c1c1] md:text-xs lg:text-sm">{{ certificate.date }}
                  </div>
                  <div class="w-full flex justify-end">
                    <div class="flex cursor-pointer items-end gap-2 text-primary">
                      <a v-if="certificate.link !== 'null'" :href="certificate.link" target="_blank" rel="noreferrer"
                        title="View certificate" class="transition-all hover:text-accent">
                        <svg stroke="currentColor" fill="none" stroke-width="2" viewBox="0 0 24 24"
                          stroke-linecap="round" stroke-linejoin="round" height="18" width="18"
                          xmlns="http://www.w3.org/2000/svg">
                          <path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"></path>
                          <polyline points="15 3 21 3 21 9"></polyline>
                          <line x1="10" y1="14" x2="21" y2="3"></line>
                        </svg>
                      </a>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
        <div v-if="isLoading" class=" loading-overlay flex justify-center items-center h-full">
          <div class="spinner ease-linear rounded-full border-4 border-t-4 border-gray-200 h-12 w-12 mb-4"></div>
        </div>
      </section>
    </article>
  </div>
</template>

<script>
export default {
  data() {
    return {
      activeTab: 1,
      items: [
        {
          id: 1,
          name: 'Domura',
          imageUrl: 'Domura',
          status: `Domura is an appliance cleaning app for Indonesian homeowners, built by team DUE Studios, five of us (a project manager, two coders, and two designers), for the Sunrise Challenge, the last challenge at Apple Developer Academy @ BINUS – Bali, and now available on the App Store. The challenge left the idea completely open, so our team chose to help homeowners prevent costly appliance breakdowns with simple DIY maintenance steps and reminders when maintenance is due. You add your fridge, washing machine, or gas stove, Domura sets a cleaning schedule based on how often you use it and reminds you when a cleaning is due, then walks you through each cleaning with step-by-step 3D guides alongside Domu, a cheerful quokka. Every finished cleaning shows the money it helped save, with before and after photos, streaks, and badges, and everyone in a home can share the same appliances and schedule. As one of the coders, I built the app's front end, turning every screen the designers made into SwiftUI and connecting it to the Supabase backend.`,
          tech: 'Swift, SwiftUI, RealityKit, Rive, Supabase, Live Activities',
          github: 'https://github.com/DUE-Studios',
          demo: 'https://apps.apple.com/id/app/domura/id6823553968'
        },
        {
          id: 2,
          name: 'Ataste',
          imageUrl: 'Ataste',
          status: `Ataste is a group-ordering app for Atas Artisan, a local bakery in Bali, built with my friend Johar as a side project outside the Academy challenges, and now available on the App Store. We collaborated on the whole app together. Friends join a group order with one link and each adds their own items, then Ataste tracks the free-delivery threshold, splits whole cakes by the slice, writes the WhatsApp order in the format Atas expects, and tracks everyone's payment to the host. Ataste is an independent app and is not affiliated with Atas Artisan.`,
          tech: 'Swift, SwiftUI, Supabase, WhatsApp',
          github: 'null',
          demo: 'https://apps.apple.com/id/app/ataste/id6818088705',
          drive: 'https://drive.google.com/drive/folders/1so6Qllz4ZehJ81heJIfhLyVS21TcC2Gb?usp=sharing'
        },
        {
          id: 3,
          name: 'iEat',
          imageUrl: 'iEat',
          status: `iEat is a culinary app that helps you find something to eat nearby, built as a solo project for Challenge 6 (SOLO) at Apple Developer Academy @ BINUS – Bali. In this challenge each of us chose the Swift concepts we wanted to learn, and I picked structures, classes, optional values, and inheritance, applying them in the app's data models, then added MapKit to push myself further. You pick a craving or type one in, iEat searches places around your location, and you browse them as a list or on a map, filter by distance, rating, and opening hours, and get directions in Apple Maps.`,
          tech: 'Swift, SwiftUI, MapKit, Core Location',
          github: 'https://github.com/StevanusFelixiano/iEat',
          demo: 'null'
        },
        {
          id: 4,
          name: 'Play Sight',
          imageUrl: 'PlaySight',
          status: `Play Sight is a badminton session app made for the Awan Minton community in Bali, built by team GoodMinton, five of us (three coders and two designers), for Challenge 5 (Community) at Apple Developer Academy @ BINUS – Bali, and now available on the App Store. The challenge was about working hand in hand with a local Bali community and using technology to support them. A host creates a session with courts, date, time, and place, players join with an invite code, matches rotate across courts live, and at the end the app splits the court cost by matches played and collects payment proofs. As one of the coders, I built Sign in with Apple, the onboarding and profile setup, the animated launch screen, the settings screens, and the session calendar and time picker, built the app's notifications, and uploaded builds to TestFlight.`,
          tech: 'Swift, SwiftUI, Supabase, Sign in with Apple, Live Activities',
          github: 'null',
          demo: 'https://apps.apple.com/us/app/play-sight-badminton/id6799792703',
          drive: 'https://drive.google.com/drive/folders/1cBP2UCC5Gzde9A4tHialw-1qYSZlZE6M?usp=sharing'
        },
        {
          id: 5,
          name: 'Thump',
          imageUrl: 'Thump',
          status: `Thump is a tension-relief system that pairs an iPhone and Apple Watch app with a custom ESP32 smart pillow, built by a team of five (three coders and two designers) for Challenge 4 (Tech & Framework Challenge) at Apple Developer Academy @ BINUS – Bali, and shipped to TestFlight. The challenge was about exploring Apple technologies and building an app where the chosen frameworks truly belong together, so our team picked IoT, with Core Bluetooth as the main framework and HealthKit alongside it. While you study, code, or game, the Apple Watch tracks your heart rate and uses Core Motion to check that you are sitting still. When a potential tension episode is detected, the iPhone lights up the pillow over Bluetooth, you punch it to let off steam, and the app logs your punches and recovery time. As one of the coders, I built the iPhone app's data models, onboarding, activity list, and live tracking screen with cues for each user state. On the Apple Watch, I built the HealthKit heart-rate service, including the resting heart rate baseline, and the connection between the iPhone and the Watch. I also uploaded the app to TestFlight.`,
          tech: 'Swift, SwiftUI, Core Bluetooth, HealthKit, Core Motion, watchOS, ESP32',
          github: 'https://github.com/StevanusFelixiano/iStack',
          demo: 'null'
        },
        {
          id: 6,
          name: 'MoM',
          imageUrl: 'MoM',
          status: `MoM is a gentle workout app for mothers with toddlers, built by a team of six (four coders and two designers) for Challenge 3 (From Pieces to Product) at Apple Developer Academy @ BINUS – Bali, and shipped to TestFlight. Busy mothers rarely have the time or a gym nearby to stay active, so MoM starts with a quick energy check-in and recommends a guided workout that fits how they feel that day, followed by a calming breathing cooldown. As one of the coders, I built the onboarding and add-name screens, the breathing exercise, workout video, and post-exercise screens, the header, menu button, and workout plan page, and the accessibility features for larger text and dark mode, and fixed workout randomizing across the app.`,
          tech: 'Swift, SwiftUI, YouTubePlayerKit, AVFoundation',
          github: 'https://github.com/StevanusFelixiano/PiecestoProduct',
          demo: 'null'
        },
        {
          id: 7,
          name: 'Academy Stocks',
          imageUrl: 'AcademyStocks',
          status: `Academy Stocks is a recreation of Apple's Stocks app, built by a team of two for Challenge 2 (Recreate and Remix) at Apple Developer Academy @ BINUS – Bali. The goal was to rebuild a native iOS app faithfully, then reimagine it with our own ideas. Each learner picked their top three from a set of native iOS apps, and I was paired with a friend who also chose Stocks. We recreated the Watchlist and Business News experience in SwiftUI, then remixed it by splitting the single-screen app into a tab bar with Watchlist, Discovery, News, and Search, and adding a Discovery tab with an IHSG, NASDAQ, and S&P 500 chart switcher and market mover lists. Market charts use live data from Yahoo Finance. I built the tab bar, the News tab with its scrolling stock ticker, the Discovery tab with the live index chart and market movers, and the stock detail sheet with an interactive price chart and time-range picker, along with the data models and Yahoo Finance networking.`,
          tech: 'Swift, SwiftUI, Swift Charts, Combine, Yahoo Finance API',
          github: 'https://github.com/StevanusFelixiano/Recreate-Remake',
          demo: 'null'
        },
        {
          id: 8,
          name: 'Coffi',
          imageUrl: 'Coffi',
          status: `Coffi is a high-fidelity iOS app prototype designed by a team of six for Challenge 1 (Help an Academy Friend) at Apple Developer Academy @ BINUS – Bali. The challenge explored how technology can make our friends' lives better. We chose to help one of our Academy friends, who was interested in learning about coffee and dreams of opening a coffee shop one day, but didn't have enough resources to learn. Coffi was designed to help them learn to manually brew coffee by taking part in the process through a simulation game. Following Apple's principle of designing with empathy, we shaped the experience around our friend's needs rather than our own preferences. As a design-only challenge, we took the idea from concept to a hi-fi prototype in Sketch without writing code. In the simulation, users set a target taste between sour and bitter and between weak and strong, follow guided steps for bean weight, grind size, and brewing, then get a summary comparing the aimed and actual outcome with an accuracy score, a recommendation, and a brew history.`,
          tech: 'Sketch, Hi-Fi Prototyping, UI/UX Design',
          github: 'https://github.com/StevanusFelixiano/HelpAFriend',
          demo: 'null'
        },
        {
          id: 9,
          name: 'Bali Budget Buddy',
          imageUrl: 'MyBaliApp',
          status: `Bali Budget Buddy is a personal expense tracker built as a solo project for Challenge 0 (My Bali App) at Apple Developer Academy @ BINUS – Bali. The challenge explored how technology can help us navigate new experiences, by building a personal app that supports, organizes, tracks, or navigates something in our new life in Bali or the Academy. The problem I chose was tracking expenses, so the app lets users record income and expenses with a date, amount, category, account, and note, and view monthly income, expense, and total summaries.`,
          tech: 'Swift, SwiftUI, UIKit, Combine',
          github: 'https://github.com/StevanusFelixiano/MyBaliApp',
          demo: 'null'
        },
        {
          id: 10,
          name: 'Isle Of Balance',
          imageUrl: 'Isle Of Balance',
          status: `Isle of Balance is an educational Virtual Reality (VR) game aimed at teaching ecological balance and environmental awareness, particularly for children and nature enthusiasts. Developed using Unity and C#, the game leverages immersive interactions through the XR Interaction Toolkit, enabling players to engage with responsive environments and complete nature-based challenges. The project supports SDG 15 – Life on Land, by promoting biodiversity education and sustainability values through interactive gameplay.`,
          tech: 'Unity, C#, XR Interaction Toolkit, Virtual Reality (VR)',
          github: 'https://github.com/StevanusFelixiano/IsleOfBalance',
          demo: 'https://drive.google.com/drive/folders/15YOgNm3FMxE_rCxGKWo3qlrtKeSfUZBb?usp=sharing'
        },
        {
          id: 11,
          name: 'Major Finder',
          imageUrl: 'Major-Finder',
          status: `MajorFinder is a smart web application designed to help Informatics students determine their most suitable academic major and minor based on their personal interests, academic performance, and career goals. Built using Streamlit, the system applies Fuzzy Logic and Analytical Hierarchy Process (AHP) to deliver accurate, data-driven recommendations. The application features an intuitive UI for student input, a Fuzzy & AHP-based scoring system, and provides visualized results along with downloadable reports.`,
          tech: 'Python, Streamlit, Fuzzy Logic, AHP',
          github: 'https://github.com/StevanusFelixiano/ProyekSoftcom',
          demo: 'https://majorfinder.streamlit.app/'
        },
        {
          id: 12,
          name: 'NoteBoost',
          imageUrl: 'Noteboost',
          status: 'NoteBoost is an online platform designed to help students take and improve their notes through a smart feature that adapts content based on their grade level and subject matter. Focused on supporting learners from elementary to high school, NoteBoost aims to enhance study effectiveness and broaden academic insight. This project is part of our effort to support the United Nations’ Sustainable Development Goal 4: ensuring inclusive and equitable quality education for all. In this project, I worked as a Backend Developer, responsible for building APIs, implementing authentication, and integrating AI capabilities using the Gemini API. I also handled the integration between the frontend and backend, ensuring smooth communication and functionality across the entire application.',
          tech: 'React,js, Express.js, Firebase, Google Cloud Platform',
          github: 'https://github.com/raythrp/NoteBoost-serve',
          demo: 'https://www.noteboost.site/'
        },
        {
          id: 13,
          name: 'FishGuard',
          imageUrl: 'FishGuard',
          status: 'FishGuard is a Capstone Project of the Bangkit Academy 2024 Batch 2, aimed at supporting marine biodiversity conservation through the use of machine learning and computer vision. The project enables users to identify protected fish species via a mobile app by uploading fish photos for accurate classification. As a Machine Learning Engineer, I was responsible for developing detection and classification models, building RESTful APIs for data integration, and collaborating with the app development team to ensure seamless user experience and model deployment.',
          tech: 'Python, TensorFlow',
          github: 'https://github.com/FishGuard-Capstone',
          demo: 'https://drive.google.com/drive/folders/1v361Pu2Y7y_2jpWg-_COtmBCovBKV7Qh?usp=drive_link'
        },
        {
          id: 14,
          name: 'Trash Bin Robot with Computer Vision',
          imageUrl: 'Trash Bin Robot',
          status: 'As the final project for the Robotics Practicum course, My team and I developed a smart trash bin robot powered by Computer Vision using Mediapipe v5. The robot recognizes hand gestures through pose estimation and responds when a user raises their hand by autonomously approaching them. It follows the user’s movements, opens the lid automatically for waste disposal, and closes it afterward—fully contactless and intuitive.',
          tech: 'Arduino, Python, OpenCV',
          github: 'https://github.com/fahri22002/Robot-Tongsampah-dengan-Computer-Vision-dari-Mediapipe5',
          demo: 'null'
        },
        {
          id: 15,
          name: 'Clustering of Aerial Images',
          imageUrl: 'Cluster',
          status: 'This project utilizes K-Means clustering to segment aerial imagery captured by drones into visually distinct land cover types. Implemented using Streamlit for interactivity, the application allows users to upload images and view the segmentation results in real time. Each cluster represents a unique land characteristic on extracted color and texture features.',
          tech: 'Ipynb, Python, Streamlit',
          github: 'https://github.com/StevanusFelixiano/UTSDataMining',
          demo: 'null'
        },
        {
          id: 16,
          name: 'Fruit & Vegetable Classification With CNN',
          imageUrl: 'Fruit Detection',
          status: 'This project aims to classify images of fruits and vegetables using a Convolutional Neural Network (CNN) model. First, the image data is pre-processed through resizing, normalization, and augmentation to improve model performance. The CNN model is then trained on the prepared dataset consisting of various fruit and vegetable categories. After training, the model is evaluated using validation and testing datasets, showing good accuracy in correctly classifying different types of fruits and vegetables.',
          tech: 'Python, Streamlit',
          github: 'https://github.com/WrathSnail/Fruit-and-Vegetable-recognition',
          demo: 'null'
        },
        {
          id: 17,
          name: 'The Weeknd Website',
          imageUrl: 'TheWeeknd',
          status: 'This project focused on developing a dynamic and interactive website dedicated to The Weeknd, leveraging CodeIgniter 4 as the framework. The website highlights The Weeknd’s music, albums, tour schedules, and latest news, featuring a user-friendly design that enhances visitor engagement. A modern, responsive layout was crafted using HTML and CSS to ensure seamless performance across different devices and screen sizes. XAMPP was utilized as the local development environment, while PHP powered the server-side functionalities, enabling smooth integration with MySQL databases for efficient storage and management of user data, content, and multimedia resources.',
          tech: 'HTML, CSS, CodeIgniter4, JavaScript, MySQL',
          github: 'https://github.com/Clah7/TheWeeknd',
          demo: 'null'
        }
      ],
      certificates: [
        {
          id: 1,
          name: 'Advanced Computer Vision with TensorFlow',
          date: 'Issued Dec 2024',
          imageUrl: 'Advanced Computer Vision with TensorFlow',
          link: 'https://coursera.org/share/9b5fadccd23f6fb4123a593435d7922e',
        },
        {
          id: 2,
          name: 'Build Basic Generative Adversarial Networks (GANs)',
          date: 'Issued Dec 2024',
          imageUrl: 'Build Basic Generative Adversarial Networks',
          link: 'https://coursera.org/share/92ed6db8481c0f06a504ce9c54c6850f',
        },
        {
          id: 3,
          name: 'Custom and Distributed Training with TensorFlow',
          date: 'Issued Dec 2024',
          imageUrl: 'Custom and Distributed Training with TensorFlow',
          link: 'https://coursera.org/share/4a62ca21db32700af801b2261957e915',
        },
        {
          id: 4,
          name: 'Generative AI for Everyone',
          date: 'Issued Dec 2024',
          imageUrl: 'Generative AI for Everyone',
          link: 'https://coursera.org/share/a36394647d7f4ee25db2ae62a911af18',
        },
        {
          id: 5,
          name: 'Browser-based Models with TensorFlow.js',
          date: 'Issued Nov 2024',
          imageUrl: 'Browser-based Models with TensorFlow',
          link: 'https://coursera.org/share/d8609212d9951e8ff9cbc2ad65896dc0',
        },
        {
          id: 6,
          name: 'Custom Models, Layers, and Loss Functions with TensorFlow',
          date: 'Issued Nov 2024',
          imageUrl: 'Custom Models, Layers, and Loss Functions with TensorFlow',
          link: 'https://coursera.org/share/bf9d87dc174295f61436c4fef4316dc9',
        },
        {
          id: 7,
          name: 'Data Pipelines with TensorFlow Data Services',
          date: 'Issued Nov 2024',
          imageUrl: 'Data Pipelines with TensorFlow Data Services',
          link: 'https://coursera.org/share/ca84c377d4d6c092891b392ce8d8ae7d',
        },
        {
          id: 8,
          name: 'Device-based Models with TensorFlow Lite',
          date: 'Issued Nov 2024',
          imageUrl: 'Device-based Models with TensorFlow Lite',
          link: 'https://coursera.org/share/714254a59a855804409ab76923bcd063',
        },
        {
          id: 9,
          name: 'Structuring Machine Learning Projects',
          date: 'Issued Nov 2024',
          imageUrl: 'Structuring Machine Learning Projects',
          link: 'https://coursera.org/share/058b72cde8828c52ffdca0b9d30313cb',
        },
        {
          id: 10,
          name: 'Advanced Learning Algorithms',
          date: 'Issued Oct 2024',
          imageUrl: 'Advanced Learning Algorithms',
          link: 'https://coursera.org/share/9451d9e2223769843af0040b90654f7c',
        },
        {
          id: 11,
          name: 'Belajar Analisis Data dengan Python',
          date: 'Issued Oct 2024',
          imageUrl: 'Belajar Analisis Data Dengan Python',
          link: 'https://www.dicoding.com/certificates/GRX54L5V2P0M',
        },
        {
          id: 12,
          name: 'Convolutional Neural Networks in TensorFlow',
          date: 'Issued Oct 2024',
          imageUrl: 'Convolutional Neural Networks in TensorFlow',
          link: 'https://coursera.org/share/33e0db402758dd0ada6d0387fb98de0c',
        },
        {
          id: 13,
          name: 'DeepLearning.AI TensorFlow Developer Specialization',
          date: 'Issued Oct 2024',
          imageUrl: 'DeepLearning.AI TensorFlow Developer Specialization',
          link: 'https://coursera.org/share/dd7330bfbbf2c8ef8c51c6aa7c3164c5',
        },
        {
          id: 14,
          name: 'Introduction to TensorFlow for Artificial Intelligence, Machine Learning, and Deep Learning',
          date: 'Issued Oct 2024',
          imageUrl: 'Introduction to TensorFlow for Artificial Intelligence, Machine Learning, and Deep Learning',
          link: 'https://coursera.org/share/754440be9389bdb426141f9a7cec1354',
        },
        {
          id: 15,
          name: 'Linear Algebra for Machine Learning and Data Science',
          date: 'Issued Oct 2024',
          imageUrl: 'Linear Algebra for Machine Learning and Data Science',
          link: 'https://coursera.org/share/2553104e9bb93ef56e7b90bc3ecc08e3',
        },
        {
          id: 16,
          name: 'Machine Learning Specialization',
          date: 'Issued Oct 2024',
          imageUrl: 'Machine Learning Specialization',
          link: 'https://coursera.org/share/0e57fd0e0bb4df1f76d50b79bf763611',
        },
        {
          id: 17,
          name: 'Natural Language Processing in TensorFlow',
          date: 'Issued Oct 2024',
          imageUrl: 'Natural Language Processing in TensorFlow',
          link: 'https://coursera.org/share/37f8c890ce6578b04ae50fbbc36e3ae8',
        },
        {
          id: 18,
          name: 'Sequence, Time Series and Prediction',
          date: 'Issued Oct 2024',
          imageUrl: 'Sequence, Time Series and Prediction',
          link: 'https://coursera.org/share/2549e5abb48cb1da17ab0918f4dc2c0f',
        },
        {
          id: 19,
          name: 'Supervised Machine Learning: Regression and Classification',
          date: 'Issued Oct 2024',
          imageUrl: 'Supervised Machine Learning Regression',
          link: 'https://coursera.org/share/c2f34e7e7fcc6d175c50f48b6add9cec',
        },
        {
          id: 20,
          name: 'Unsupervised Learning, Recommenders, Reinforcement Learning',
          date: 'Issued Oct 2024',
          imageUrl: 'Unsupervised Learning, Recommenders, Reinforcement Learning',
          link: 'https://coursera.org/share/ac61ce54329a84e353fbc5aefcadb7d0',
        },
        {
          id: 21,
          name: 'Crash Course on Python',
          date: 'Issued Sep 2024',
          imageUrl: 'Crash Course on Python',
          link: 'https://coursera.org/share/92b8af19840c1977d9a0dbd5aec27c63',
        },
        {
          id: 22,
          name: 'Using Python to Interact with the Operating System',
          date: 'Issued Sep 2024',
          imageUrl: 'Using Python to Interact with the Operating System',
          link: 'https://coursera.org/share/fd4429c7f55660b0459dbfe932bc4df8',
        },
        {
          id: 23,
          name: 'TOEFL ITP',
          date: 'Issued Oct 2021',
          imageUrl: 'Sertifikat TOEFL',
          link: 'https://drive.google.com/file/d/19j7SIL7KJoH06TcsbrXR9oqdNztDVLdH/view?usp=sharing',
        }
      ],
      isLoading: false
    };
  },
  computed: {
    headerTitle() {
      return this.activeTab === 1
        ? "Past Project Experience"
        : "Certificates";
    },
    headerSubtitle() {
      return this.activeTab === 1
        ? "Explore the projects I've worked on so far"
        : "Explore the certificates I've earned";
    },
  },
  methods: {
    getImageUrl(imageUrl) {
      const supportedFormats = ['jpg', 'png', 'gif'];
      for (let format of supportedFormats) {
        let fullPath = `/img/${imageUrl}.${format}`;
        if (this.imageExists(fullPath)) {
          return fullPath;
        }
      }
      return '';
    },
    getImageUrlPng(imageUrl) {
      const supportedFormats = ['png'];
      for (let format of supportedFormats) {
        let fullPath = `/img/${imageUrl}.${format}`;
        if (this.imageExists(fullPath)) {
          return fullPath;
        }
      }
      return '';
    },
    imageExists(url) {
      const http = new XMLHttpRequest();
      http.open('HEAD', url, false);
      http.send();
      return http.status !== 404;
    },
    switchTabWithLoading(tabNumber) {
      this.isLoading = true;
      setTimeout(() => {
        this.activeTab = tabNumber;
        this.isLoading = false;
      }, 500);
    }
  }
};
</script>

<style scoped>
.fade-slide-enter-active,
.fade-slide-leave-active {
  transition: opacity 0.2s ease, transform 0.2s ease;
}

.fade-zoom-in {
  animation: fadeZoomIn 0.4s ease-in-out;
  animation-delay: 0.2s;
  animation-fill-mode: both;
}

@keyframes fadeZoomIn {
  0% {
    opacity: 0;
    transform: scale(0.5);
  }

  100% {
    opacity: 1;
    transform: scale(1);
  }
}

.tabs button {
  padding: 0.5rem 1rem;
  background: #1e1e1f;
  border: 1px solid #383838;
  border-radius: 0.375rem;
  color: #c1c1c1;
  cursor: pointer;
  transition: background 0.3s, color 0.3s;
}

.tabs button:hover {
  background: #282828;
  color: #ffffff;
}

.tabs .active-tab {
  background: #00f9ff;
  color: #1e1e1f;
  font-weight: bold;
}

.item-card {
  transition: transform 0.3s, box-shadow 0.3s;
}

.item-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
}

.item-card:hover {
  transition: transform 0.3s ease;
  transform: translateY(-8px);
}

svg:hover {
  stroke: #00f9ff;
}

@keyframes fadeZoomIn {
  0% {
    opacity: 0;
    transform: scale(0.5);
  }

  100% {
    opacity: 1;
    transform: scale(1);
  }
}

.fade-zoom-in {
  animation: fadeZoomIn 1s ease-in-out;
}

.tabs button {
  background: none;
  border: none;
  padding: 10px 20px;
  cursor: pointer;
  transition: color 0.3s ease;
}

.tabs button:hover {
  color: #00aaff;
}

.tabs button.text-white.border-b-2.border-blue-300 {
  color: #00aaff;
}

@media (max-width: 640px) {
  .tabs button.active-tab {
    background: #24c9fb;
    color: #1e1e1f;
    font-weight: bold;
  }

  .tabs button {
    color: #c1c1c1;
    background: #1e1e1f;
    border: 1px solid #383838;
  }

  .tabs button:hover {
    color: #ffffff;
    background: #282828;
  }
}

.loading-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: rgba(0, 0, 0, 0.5);
  z-index: 1000;
}
.spinner {
  border: 0.25rem solid #f3f3f3;
  border-top: 0.25rem solid #3498db;
  border-radius: 50%;
  width: 2rem;
  height: 2rem;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}
</style>
