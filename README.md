<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The salon - Premier Family Salon & Academy in Karnal</title>
    <meta name="description" content="The salon - A family salon and academy in Karnal. Expert hair styling, bridal makeup, and professional training. Rated 4.4/5 stars.">
    
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    
    <!-- Font Awesome for Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <style>
        /* ========== CSS VARIABLES ========== */
        :root {
            --primary: #D4AF37;
            --primary-dark: #B8962E;
            --secondary: #E8B4B8;
            --bg-light: #F9F9F9;
            --bg-white: #FFFFFF;
            --text-dark: #333333;
            --text-light: #666666;
            --text-white: #FFFFFF;
            --shadow: 0 4px 20px rgba(0,0,0,0.08);
            --shadow-hover: 0 8px 30px rgba(0,0,0,0.12);
            --radius: 12px;
            --transition: all 0.3s ease;
        }

        /* ========== RESET & BASE ========== */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Poppins', sans-serif;
            line-height: 1.6;
            color: var(--text-dark);
            background-color: var(--bg-white);
            overflow-x: hidden;
        }

        a {
            text-decoration: none;
            color: inherit;
        }

        ul {
            list-style: none;
        }

        img {
            max-width: 100%;
            height: auto;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* ========== BUTTONS ========== */
        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            padding: 14px 32px;
            border-radius: 50px;
            font-weight: 600;
            font-size: 16px;
            cursor: pointer;
            transition: var(--transition);
            border: none;
            text-transform: capitalize;
        }

        .btn-primary {
            background: var(--primary);
            color: var(--text-white);
        }

        .btn-primary:hover {
            background: var(--primary-dark);
            transform: translateY(-2px);
            box-shadow: var(--shadow-hover);
        }

        .btn-secondary {
            background: transparent;
            color: var(--text-white);
            border: 2px solid var(--text-white);
        }

        .btn-secondary:hover {
            background: var(--text-white);
            color: var(--primary);
        }

        .btn-outline {
            background: transparent;
            border: 2px solid var(--primary);
            color: var(--primary);
        }

        .btn-outline:hover {
            background: var(--primary);
            color: var(--text-white);
        }

        /* ========== HEADER ========== */
        .header {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            background: var(--bg-white);
            box-shadow: var(--shadow);
            z-index: 1000;
            padding: 15px 0;
        }

        .header-inner {
            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .logo {
            font-size: 24px;
            font-weight: 700;
            color: var(--text-dark);
        }

        .logo span {
            color: var(--primary);
        }

        .nav-links {
            display: flex;
            align-items: center;
            gap: 30px;
        }

        .nav-links a {
            font-weight: 500;
            transition: var(--transition);
            position: relative;
        }

        .nav-links a:hover {
            color: var(--primary);
        }

        .header-cta {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .phone-btn {
            display: flex;
            align-items: center;
            gap: 8px;
            color: var(--primary);
            font-weight: 600;
        }

        .phone-btn:hover {
            color: var(--primary-dark);
        }

        /* Mobile Menu Toggle */
        .menu-toggle {
            display: none;
            flex-direction: column;
            gap: 5px;
            cursor: pointer;
        }

        .menu-toggle span {
            width: 25px;
            height: 2px;
            background: var(--text-dark);
            transition: var(--transition);
        }

        /* ========== HERO SECTION ========== */
        .hero {
            min-height: 100vh;
            background: linear-gradient(135deg, rgba(0,0,0,0.6) 0%, rgba(0,0,0,0.4) 100%),
                        url('https://images.unsplash.com/photo-1560066984-138dadb4c035?ixlib=rb-4.0.3&auto=format&fit=crop&w=1920&q=80');
            background-size: cover;
            background-position: center;
            display: flex;
            align-items: center;
            padding-top: 80px;
        }

        .hero-content {
            max-width: 700px;
        }

        .hero-badge {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            background: rgba(255,255,255,0.15);
            backdrop-filter: blur(10px);
            padding: 8px 16px;
            border-radius: 50px;
            color: var(--text-white);
            font-size: 14px;
            margin-bottom: 20px;
        }

        .hero-badge i {
            color: #FFD700;
        }

        .hero h1 {
            font-size: 56px;
            font-weight: 700;
            color: var(--text-white);
            line-height: 1.2;
            margin-bottom: 20px;
        }

        .hero p {
            font-size: 18px;
            color: rgba(255,255,255,0.9);
            margin-bottom: 30px;
        }

        .hero-buttons {
            display: flex;
            gap: 15px;
            flex-wrap: wrap;
        }

        /* ========== TRUST BADGE ========== */
        .trust-bar {
            background: var(--bg-light);
            padding: 30px 0;
        }

        .trust-inner {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 40px;
            flex-wrap: wrap;
        }

        .trust-item {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .trust-icon {
            width: 50px;
            height: 50px;
            background: var(--primary);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--text-white);
            font-size: 20px;
        }

        .trust-text h4 {
            font-size: 24px;
            font-weight: 700;
            color: var(--text-dark);
        }

        .trust-text p {
            font-size: 14px;
            color: var(--text-light);
        }

        /* ========== SERVICES SECTION ========== */
        .services {
            padding: 100px 0;
            background: var(--bg-white);
        }

        .section-header {
            text-align: center;
            margin-bottom: 60px;
        }

        .section-tag {
            display: inline-block;
            color: var(--primary);
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 2px;
            font-size: 14px;
            margin-bottom: 10px;
        }

        .section-header h2 {
            font-size: 42px;
            font-weight: 700;
            color: var(--text-dark);
            margin-bottom: 15px;
        }

        .section-header p {
            color: var(--text-light);
            max-width: 600px;
            margin: 0 auto;
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
        }

        .service-card {
            background: var(--bg-light);
            border-radius: var(--radius);
            padding: 40px 30px;
            text-align: center;
            transition: var(--transition);
            border: 1px solid transparent;
        }

        .service-card:hover {
            background: var(--bg-white);
            border-color: var(--primary);
            box-shadow: var(--shadow);
            transform: translateY(-5px);
        }

        .service-icon {
            width: 80px;
            height: 80px;
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 20px;
            font-size: 32px;
            color: var(--text-white);
        }

        .service-card h3 {
            font-size: 22px;
            font-weight: 600;
            margin-bottom: 12px;
            color: var(--text-dark);
        }

        .service-card p {
            color: var(--text-light);
            margin-bottom: 20px;
        }

        .service-price {
            font-size: 14px;
            color: var(--primary);
            font-weight: 600;
        }

        /* ========== ACADEMY SECTION ========== */
        .academy {
            padding: 100px 0;
            background: var(--bg-light);
        }

        .academy-inner {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            align-items: center;
        }

        .academy-image {
            position: relative;
        }

        .academy-image img {
            border-radius: var(--radius);
            box-shadow: var(--shadow);
        }

        .academy-badge {
            position: absolute;
            bottom: -20px;
            right: -20px;
            background: var(--primary);
            color: var(--text-white);
            padding: 20px;
            border-radius: var(--radius);
            text-align: center;
            box-shadow: var(--shadow);
        }

        .academy-badge h3 {
            font-size: 36px;
            font-weight: 700;
        }

        .academy-badge p {
            font-size: 14px;
        }

        .academy-content h2 {
            font-size: 42px;
            font-weight: 700;
            margin-bottom: 20px;
            color: var(--text-dark);
        }

        .academy-content > p {
            color: var(--text-light);
            margin-bottom: 30px;
        }

        .academy-features {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
            margin-bottom: 30px;
        }

        .academy-feature {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .academy-feature i {
            color: var(--primary);
            font-size: 18px;
        }

        /* ========== TESTIMONIALS ========== */
        .testimonials {
            padding: 100px 0;
            background: var(--bg-white);
        }

        .testimonials-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 30px;
        }

        .testimonial-card {
            background: var(--bg-light);
            border-radius: var(--radius);
            padding: 30px;
            transition: var(--transition);
        }

        .testimonial-card:hover {
            box-shadow: var(--shadow);
        }

        .testimonial-header {
            display: flex;
            align-items: center;
            gap: 15px;
            margin-bottom: 20px;
        }

        .testimonial-avatar {
            width: 60px;
            height: 60px;
            background: var(--primary);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--text-white);
            font-size: 24px;
            font-weight: 600;
        }

        .testimonial-info h4 {
            font-size: 18px;
            font-weight: 600;
            color: var(--text-dark);
        }

        .testimonial-stars {
            color: #FFD700;
            font-size: 14px;
        }

        .testimonial-text {
            color: var(--text-light);
            font-style: italic;
            line-height: 1.8;
        }

        .google-review-link {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            color: #4285F4;
            font-weight: 600;
            margin-top: 20px;
        }

        /* ========== CONTACT SECTION ========== */
        .contact {
            padding: 100px 0;
            background: linear-gradient(135deg, var(--text-dark) 0%, #1a1a1a 100%);
        }

        .contact-inner {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
        }

        .contact-info h2 {
            font-size: 42px;
            font-weight: 700;
            color: var(--text-white);
            margin-bottom: 20px;
        }

        .contact-info > p {
            color: rgba(255,255,255,0.7);
            margin-bottom: 40px;
        }

        .contact-details {
            display: flex;
            flex-direction: column;
            gap: 25px;
        }

        .contact-item {
            display: flex;
            align-items: flex-start;
            gap: 15px;
        }

        .contact-item i {
            width: 50px;
            height: 50px;
            background: rgba(255,255,255,0.1);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--primary);
            font-size: 18px;
        }

        .contact-item-text h4 {
            color: var(--text-white);
            font-weight: 600;
            margin-bottom: 5px;
        }

        .contact-item-text p {
            color: rgba(255,255,255,0.7);
        }

        .contact-form {
            background: var(--bg-white);
            border-radius: var(--radius);
            padding: 40px;
        }

        .contact-form h3 {
            font-size: 24px;
            font-weight: 600;
            margin-bottom: 25px;
            color: var(--text-dark);
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            font-weight: 500;
            margin-bottom: 8px;
            color: var(--text-dark);
        }

        .form-group input,
        .form-group select,
        .form-group textarea {
            width: 100%;
            padding: 14px 18px;
            border: 1px solid #E0E0E0;
            border-radius: 8px;
            font-family: inherit;
            font-size: 15px;
            transition: var(--transition);
        }

        .form-group input:focus,
        .form-group select:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: var(--primary);
            box-shadow: 0 0 0 3px rgba(212, 175, 55, 0.1);
        }

        .form-group textarea {
            resize: vertical;
            min-height: 120px;
        }

        .contact-form .btn {
            width: 100%;
        }

        /* ========== MAP SECTION ========== */
        .map-section {
            height: 400px;
        }

        .map-section iframe {
            width: 100%;
            height: 100%;
            border: 0;
        }

        /* ========== FOOTER ========== */
        .footer {
            background: #1a1a1a;
            padding: 60px 0 30px;
            color: rgba(255,255,255,0.7);
        }

        .footer-inner {
            display: grid;
            grid-template-columns: 2fr 1fr 1fr 1fr;
            gap: 40px;
            margin-bottom: 40px;
        }

        .footer-brand .logo {
            color: var(--text-white);
            margin-bottom: 20px;
            display: inline-block;
        }

        .footer-brand p {
            margin-bottom: 20px;
        }

        .social-links {
            display: flex;
            gap: 12px;
        }

        .social-links a {
            width: 40px;
            height: 40px;
            background: rgba(255,255,255,0.1);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
