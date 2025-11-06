<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Global News Network</title>
    <style>
        /* Reset and Base Styles */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: #f8f9fa;
            color: #333;
            line-height: 1.6;
        }
        
        a {
            text-decoration: none;
            color: #0066cc;
        }
        
        /* Header Styles */
        header {
            background-color: #fff;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
            position: sticky;
            top: 0;
            z-index: 100;
        }
        
        .top-bar {
            background-color: #1a1a1a;
            color: #fff;
            padding: 8px 0;
            font-size: 0.9rem;
        }
        
        .top-bar-content {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            padding: 0 20px;
        }
        
        .logo-container {
            padding: 15px 20px;
            border-bottom: 1px solid #eee;
            max-width: 1200px;
            margin: 0 auto;
        }
        
        .logo {
            font-size: 2rem;
            font-weight: 700;
            color: #d32f2f;
        }
        
        .logo span {
            color: #1a1a1a;
        }
        
        nav {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        .nav-links {
            display: flex;
            list-style: none;
        }
        
        .nav-links li {
            padding: 15px 20px;
            border-bottom: 3px solid transparent;
            transition: all 0.3s ease;
        }
        
        .nav-links li:hover, .nav-links li.active {
            border-bottom: 3px solid #d32f2f;
        }
        
        .nav-links li a {
            color: #1a1a1a;
            font-weight: 600;
        }
        
        .mobile-menu {
            display: none;
            padding: 15px 20px;
            font-size: 1.5rem;
            cursor: pointer;
        }
        
        /* Main Content */
        .container {
            max-width: 1200px;
            margin: 30px auto;
            padding: 0 20px;
            display: grid;
            grid-template-columns: 2fr 1fr;
            gap: 30px;
        }
        
        .page {
            display: none;
        }
        
        .page.active {
            display: block;
        }
        
        /* Hero Section */
        .hero {
            margin-bottom: 30px;
        }
        
        .hero-image {
            width: 100%;
            height: 400px;
            background-color: #ddd;
            margin-bottom: 15px;
            background-image: linear-gradient(rgba(0,0,0,0.3), rgba(0,0,0,0.3)), url('https://images.unsplash.com/photo-1588681664899-f142ff2dc9b1?ixlib=rb-1.2.1&auto=format&fit=crop&w=1200&q=80');
            background-size: cover;
            background-position: center;
            display: flex;
            align-items: flex-end;
        }
        
        .hero-content {
            background: rgba(0, 0, 0, 0.7);
            color: white;
            padding: 20px;
            width: 100%;
        }
        
        .hero h1 {
            font-size: 2.2rem;
            margin-bottom: 10px;
        }
        
        /* News Grid */
        .section-title {
            font-size: 1.5rem;
            margin: 30px 0 15px;
            padding-bottom: 10px;
            border-bottom: 2px solid #d32f2f;
        }
        
        .news-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }
        
        .news-card {
            background: white;
            border-radius: 5px;
            overflow: hidden;
            box-shadow: 0 3px 10px rgba(0, 0, 0, 0.1);
            transition: transform 0.3s ease;
        }
        
        .news-card:hover {
            transform: translateY(-5px);
        }
        
        .news-image {
            height: 180px;
            background-color: #eee;
            background-size: cover;
            background-position: center;
        }
        
        .news-content {
            padding: 15px;
        }
        
        .news-category {
            display: inline-block;
            background: #d32f2f;
            color: white;
            padding: 3px 8px;
            font-size: 0.8rem;
            margin-bottom: 10px;
            border-radius: 3px;
        }
        
        .news-title {
            font-size: 1.2rem;
            margin-bottom: 10px;
            line-height: 1.4;
        }
        
        .news-excerpt {
            color: #666;
            font-size: 0.95rem;
            margin-bottom: 10px;
        }
        
        .news-meta {
            display: flex;
            justify-content: space-between;
            font-size: 0.85rem;
            color: #888;
        }
        
        /* Sidebar */
        .sidebar {
            background: white;
            border-radius: 5px;
            padding: 20px;
            box-shadow: 0 3px 10px rgba(0, 0, 0, 0.1);
        }
        
        .sidebar-section {
            margin-bottom: 30px;
        }
        
        .sidebar-title {
            font-size: 1.2rem;
            margin-bottom: 15px;
            padding-bottom: 8px;
            border-bottom: 1px solid #eee;
        }
        
        .trending-list {
            list-style: none;
        }
        
        .trending-list li {
            padding: 10px 0;
            border-bottom: 1px solid #f0f0f0;
        }
        
        .trending-list li:last-child {
            border-bottom: none;
        }
        
        /* Content Editable Styles */
        [contenteditable="true"] {
            border: 1px dashed #ccc;
            padding: 5px;
            margin: 5px 0;
            border-radius: 3px;
            transition: all 0.2s ease;
        }
        
        [contenteditable="true"]:focus {
            border: 1px dashed #0066cc;
            background-color: #f0f8ff;
            outline: none;
        }
        
        .edit-notice {
            background: #fff8e1;
            padding: 10px;
            border-radius: 5px;
            margin: 10px 0;
            font-size: 0.9rem;
            border-left: 4px solid #ffc107;
        }
        
        /* Footer */
        footer {
            background: #1a1a1a;
            color: #fff;
            padding: 40px 0 20px;
            margin-top: 50px;
        }
        
        .footer-content {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 30px;
        }
        
        .footer-section h3 {
            color: #fff;
            margin-bottom: 20px;
            font-size: 1.2rem;
        }
        
        .footer-links {
            list-style: none;
        }
        
        .footer-links li {
            margin-bottom: 10px;
        }
        
        .footer-links a {
            color: #ccc;
            transition: color 0.3s ease;
        }
        
        .footer-links a:hover {
            color: #fff;
        }
        
        .copyright {
            text-align: center;
            padding-top: 20px;
            margin-top: 30px;
            border-top: 1px solid #333;
            color: #999;
            font-size: 0.9rem;
        }
        
        /* Responsive Styles */
        @media (max-width: 992px) {
            .container {
                grid-template-columns: 1fr;
            }
            
            .footer-content {
                grid-template-columns: repeat(2, 1fr);
            }
        }
        
        @media (max-width: 768px) {
            .nav-links {
                display: none;
                flex-direction: column;
                width: 100%;
            }
            
            .nav-links.active {
                display: flex;
            }
            
            .mobile-menu {
                display: block;
            }
            
            .news-grid {
                grid-template-columns: 1fr;
            }
            
            .footer-content {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="top-bar">
            <div class="top-bar-content">
                <div class="date">Thursday, October 26, 2023</div>
                <div class="weather">Singapore: 30°C, Partly Cloudy</div>
            </div>
        </div>
        <div class="logo-container">
            <div class="logo">Global<span>News</span></div>
        </div>
        <nav>
            <div class="mobile-menu">☰</div>
            <ul class="nav-links">
                <li class="active"><a href="#" data-page="home">Home</a></li>
                <li><a href="#" data-page="asia">Asia</a></li>
                <li><a href="#" data-page="world">World</a></li>
                <li><a href="#" data-page="business">Business</a></li>
                <li><a href="#" data-page="tech">Tech</a></li>
                <li><a href="#" data-page="sports">Sports</a></li>
            </ul>
        </nav>
    </header>

    <!-- Main Content -->
    <div class="container">
        <main class="main-content">
            <!-- Home Page -->
            <div id="home" class="page active">
                <div class="edit-notice">Click on any news headline or excerpt to edit the content</div>
                
                <div class="hero">
                    <div class="hero-image">
                        <div class="hero-content">
                            <h1 contenteditable="true">ASEAN Summit Concludes with New Trade Agreements</h1>
                            <p contenteditable="true">Leaders from Southeast Asian nations have reached consensus on several key economic initiatives aimed at boosting regional cooperation.</p>
                        </div>
                    </div>
                </div>
                
                <h2 class="section-title">Top Stories</h2>
                <div class="news-grid">
                    <div class="news-card">
                        <div class="news-image" style="background-image: url('https://images.unsplash.com/photo-1593113630400-ea4288922497?ixlib=rb-1.2.1&auto=format&fit=crop&w=600&q=80')"></div>
                        <div class="news-content">
                            <span class="news-category" contenteditable="true">Politics</span>
                            <h3 class="news-title" contenteditable="true">Singapore Announces New Cabinet Reshuffle</h3>
                            <p class="news-excerpt" contenteditable="true">Several key ministries will see leadership changes as part of the government's renewal process.</p>
                            <div class="news-meta">
                                <span contenteditable="true">2 hours ago</span>
                                <span contenteditable="true">By John Tan</span>
                            </div>
                        </div>
                    </div>
                    
                    <div class="news-card">
                        <div class="news-image" style="background-image: url('https://images.unsplash.com/photo-1611974789855-9c2a0a7236a3?ixlib=rb-1.2.1&auto=format&fit=crop&w=600&q=80')"></div>
                        <div class="news-content">
                            <span class="news-category" contenteditable="true">Economy</span>
                            <h3 class="news-title" contenteditable="true">Malaysian Economy Shows Strong Q3 Growth</h3>
                            <p class="news-excerpt" contenteditable="true">Export performance and domestic consumption drive better-than-expected economic expansion.</p>
                            <div class="news-meta">
                                <span contenteditable="true">4 hours ago</span>
                                <span contenteditable="true">By Sarah Lim</span>
                            </div>
                        </div>
                    </div>
                    
                    <div class="news-card">
                        <div class="news-image" style="background-image: url('https://images.unsplash.com/photo-1581094794329-c8112a89af12?ixlib=rb-1.2.1&auto=format&fit=crop&w=600&q=80')"></div>
                        <div class="news-content">
                            <span class="news-category" contenteditable="true">Technology</span>
                            <h3 class="news-title" contenteditable="true">Indonesia's Tech Unicorn Plans Regional Expansion</h3>
                            <p class="news-excerpt" contenteditable="true">The company aims to establish operations in three new Southeast Asian markets by next year.</p>
                            <div class="news-meta">
                                <span contenteditable="true">6 hours ago</span>
                                <span contenteditable="true">By David Wong</span>
                            </div>
                        </div>
                    </div>
                </div>
                
                <h2 class="section-title">Asia Pacific</h2>
                <div class="news-grid">
                    <div class="news-card">
                        <div class="news-image" style="background-image: url('https://images.unsplash.com/photo-1540959733332-0dfd1b3b033e?ixlib=rb-1.2.1&auto=format&fit=crop&w=600&q=80')"></div>
                        <div class="news-content">
                            <span class="news-category" contenteditable="true">Environment</span>
                            <h3 class="news-title" contenteditable="true">Philippines Launches Major Reforestation Initiative</h3>
                            <p class="news-excerpt" contenteditable="true">The government plans to plant 1 million trees across the archipelago in the next 12 months.</p>
                            <div class="news-meta">
                                <span contenteditable="true">8 hours ago</span>
                                <span contenteditable="true">By Maria Santos</span>
                            </div>
                        </div>
                    </div>
                    
                    <div class="news-card">
                        <div class="news-image" style="background-image: url('https://images.unsplash.com/photo-1523482580672-f109ba8cb9be?ixlib=rb-1.2.1&auto=format&fit=crop&w=600&q=80')"></div>
                        <div class="news-content">
                            <span class="news-category" contenteditable="true">Education</span>
                            <h3 class="news-title" contenteditable="true">Vietnam Ranks High in Global Student Assessment</h3>
                            <p class="news-excerpt" contenteditable="true">The country's students outperform many developed nations in mathematics and science.</p>
                            <div class="news-meta">
                                <span contenteditable="true">10 hours ago</span>
                                <span contenteditable="true">By Tran Nguyen</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
            
            <!-- Asia Page -->
            <div id="asia" class="page">
                <div class="edit-notice">Click on any news headline or excerpt to edit the content</div>
                
                <div class="hero">
                    <div class="hero-image" style="background-image: linear-gradient(rgba(0,0,0,0.3), rgba(0,0,0,0.3)), url('https://images.unsplash.com/photo-1464817739973-0125d0e5355a?ixlib=rb-1.2.1&auto=format&fit=crop&w=1200&q=80')">
                        <div class="hero-content">
                            <h1 contenteditable="true">Southeast Asian Economies Show Resilience Amid Global Challenges</h1>
                            <p contenteditable="true">Regional integration and digital transformation helping ASEAN nations navigate economic headwinds.</p>
                        </div>
                    </div>
                </div>
                
                <h2 class="section-title">Regional News</h2>
                <div class="news-grid">
                    <div class="news-card">
                        <div class="news-image" style="background-image: url('https://images.unsplash.com/photo-1552465011-b4e30bfb9b6e?ixlib=rb-1.2.1&auto=format&fit=crop&w=600&q=80')"></div>
                        <div class="news-content">
                            <span class="news-category" contenteditable="true">Infrastructure</span>
                            <h3 class="news-title" contenteditable="true">Thailand's High-Speed Rail Project Advances</h3>
                            <p class="news-excerpt" contenteditable="true">The new line will connect Bangkok with northeastern provinces, cutting travel time significantly.</p>
                            <div class="news-meta">
                                <span contenteditable="true">3 hours ago</span>
                                <span contenteditable="true">By Chanya S.</span>
                            </div>
                        </div>
                    </div>
                    
                    <div class="news-card">
                        <div class="news-image" style="background-image: url('https://images.unsplash.com/photo-1535139262971-c51845709a48?ixlib=rb-1.2.1&auto=format&fit=crop&w=600&q=80')"></div>
                        <div class="news-content">
                            <span class="news-category" contenteditable="true">Tourism</span>
                            <h3 class="news-title" contenteditable="true">Bali Sees Return of International Visitors</h3>
                            <p class="news-excerpt" contenteditable="true">The Indonesian island reports tourist numbers approaching pre-pandemic levels.</p>
                            <div class="news-meta">
                                <span contenteditable="true">5 hours ago</span>
                                <span contenteditable="true">By Wayan P.</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
            
            <!-- World Page -->
            <div id="world" class="page">
                <div class="edit-notice">Click on any news headline or excerpt to edit the content</div>
                
                <div class="hero">
                    <div class="hero-image" style="background-image: linear-gradient(rgba(0,0,0,0.3), rgba(0,0,0,0.3)), url('https://images.unsplash.com/photo-1502920917128-1aa500764cbd?ixlib=rb-1.2.1&auto=format&fit=crop&w=1200&q=80')">
                        <div class="hero-content">
                            <h1 contenteditable="true">Global Leaders Gather for Climate Summit in New York</h1>
                            <p contenteditable="true">Urgent calls for action as new report highlights accelerating climate change impacts.</p>
                        </div>
                    </div>
                </div>
                
                <h2 class="section-title">International News</h2>
                <div class="news-grid">
                    <div class="news-card">
                        <div class="news-image" style="background-image: url('https://images.unsplash.com/photo-1587332278431-b940d80ab033?ixlib=rb-1.2.1&auto=format&fit=crop
