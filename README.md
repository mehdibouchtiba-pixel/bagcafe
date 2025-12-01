<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>B.A.G. Café - 4107A rue Saint-Denis, Montréal</title>
    <style>
        /* Variables de couleurs */
        :root {
            --cafe: #8B4513;
            --cafe-clair: #A67B5B;
            --beige: #F5F5DC;
            --blanc: #FFFFFF;
            --noir: #333333;
            --gris: #666666;
        }

        /* Styles généraux */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: var(--beige);
            color: var(--noir);
            line-height: 1.6;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        section {
            padding: 60px 0;
        }

        h1, h2, h3 {
            color: var(--cafe);
            margin-bottom: 20px;
        }

        p {
            margin-bottom: 15px;
        }

        .btn {
            display: inline-block;
            background-color: var(--cafe);
            color: var(--blanc);
            padding: 12px 25px;
            border-radius: 30px;
            text-decoration: none;
            font-weight: bold;
            transition: all 0.3s ease;
            border: none;
            cursor: pointer;
        }

        .btn:hover {
            background-color: var(--cafe-clair);
            transform: translateY(-3px);
        }

        /* Header */
        header {
            background-color: var(--blanc);
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            position: fixed;
            width: 100%;
            z-index: 1000;
        }

        .navbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 0;
        }

        .logo {
            font-size: 24px;
            font-weight: bold;
            color: var(--cafe);
            text-decoration: none;
        }

        .nav-links {
            display: flex;
            list-style: none;
        }

        .nav-links li {
            margin-left: 30px;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--noir);
            font-weight: 500;
            transition: color 0.3s ease;
        }

        .nav-links a:hover {
            color: var(--cafe);
        }

        .menu-toggle {
            display: none;
            cursor: pointer;
            font-size: 24px;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)), url('https://images.unsplash.com/photo-1501339847302-ac426a4a7cbb?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80');
            background-size: cover;
            background-position: center;
            height: 100vh;
            display: flex;
            align-items: center;
            text-align: center;
            color: var(--blanc);
            padding-top: 80px;
        }

        .hero-content h1 {
            font-size: 48px;
            margin-bottom: 20px;
            color: var(--blanc);
        }

        .hero-content p {
            font-size: 20px;
            margin-bottom: 30px;
        }

        /* À propos */
        .about {
            display: flex;
            align-items: center;
            gap: 50px;
        }

        .about-image {
            flex: 1;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }

        .about-image img {
            width: 100%;
            height: auto;
            display: block;
        }

        .about-content {
            flex: 1;
        }

        /* Menu */
        .menu {
            background-color: var(--blanc);
        }

        .menu-categories {
            display: flex;
            justify-content: center;
            margin-bottom: 40px;
            flex-wrap: wrap;
        }

        .category-btn {
            background: none;
            border: none;
            padding: 10px 20px;
            margin: 0 10px;
            font-size: 18px;
            cursor: pointer;
            color: var(--gris);
            border-bottom: 2px solid transparent;
            transition: all 0.3s ease;
        }

        .category-btn.active {
            color: var(--cafe);
            border-bottom: 2px solid var(--cafe);
        }

        .menu-items {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 30px;
        }

        .menu-item {
            background-color: var(--beige);
            border-radius: 10px;
            padding: 20px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
            transition: transform 0.3s ease;
        }

        .menu-item:hover {
            transform: translateY(-5px);
        }

        .menu-item h3 {
            display: flex;
            justify-content: space-between;
            margin-bottom: 10px;
        }

        .price {
            color: var(--cafe);
            font-weight: bold;
        }

        /* Galerie */
        .gallery {
            background-color: var(--beige);
        }

        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 20px;
        }

        .gallery-item {
            border-radius: 10px;
            overflow: hidden;
            height: 250px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }

        .gallery-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s ease;
        }

        .gallery-item:hover img {
            transform: scale(1.1);
        }

        /* Contact */
        .contact {
            background-color: var(--blanc);
        }

        .contact-container {
            display: flex;
            gap: 50px;
        }

        .contact-info, .contact-form {
            flex: 1;
        }

        .contact-details {
            margin-bottom: 30px;
        }

        .contact-detail {
            display: flex;
            align-items: center;
            margin-bottom: 15px;
        }

        .contact-detail i {
            margin-right: 15px;
            color: var(--cafe);
            font-size: 20px;
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            margin-bottom: 5px;
            font-weight: 500;
        }

        .form-group input, .form-group textarea {
            width: 100%;
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 16px;
        }

        .form-group textarea {
            height: 150px;
            resize: vertical;
        }

        /* Footer */
        footer {
            background-color: var(--noir);
            color: var(--blanc);
            padding: 40px 0 20px;
        }

        .footer-content {
            display: flex;
            justify-content: space-between;
            flex-wrap: wrap;
            margin-bottom: 30px;
        }

        .footer-section {
            flex: 1;
            min-width: 250px;
            margin-bottom: 30px;
        }

        .footer-section h3 {
            color: var(--blanc);
            margin-bottom: 20px;
        }

        .footer-links {
            list-style: none;
        }

        .footer-links li {
            margin-bottom: 10px;
        }

        .footer-links a {
            color: var(--beige);
            text-decoration: none;
            transition: color 0.3s ease;
        }

        .footer-links a:hover {
            color: var(--cafe-clair);
        }

        .social-links {
            display: flex;
            gap: 15px;
        }

        .social-links a {
            color: var(--blanc);
            font-size: 20px;
            transition: color 0.3s ease;
        }

        .social-links a:hover {
            color: var(--cafe-clair);
        }

        .copyright {
            text-align: center;
            padding-top: 20px;
            border-top: 1px solid rgba(255,255,255,0.1);
        }

        /* Responsive */
        @media (max-width: 768px) {
            .navbar {
                flex-direction: column;
                align-items: flex-start;
            }

            .nav-links {
                flex-direction: column;
                width: 100%;
                display: none;
            }

            .nav-links.active {
                display: flex;
            }

            .nav-links li {
                margin: 10px 0;
            }

            .menu-toggle {
                display: block;
                position: absolute;
                top: 20px;
                right: 20px;
            }

            .hero-content h1 {
                font-size: 36px;
            }

            .about, .contact-container {
                flex-direction: column;
            }

            .menu-categories {
                flex-direction: column;
                align-items: center;
            }

            .category-btn {
                margin: 5px 0;
            }
        }
    </style>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container">
            <nav class="navbar">
                <a href="#" class="logo">B.A.G. Café</a>
                <div class="menu-toggle" id="menuToggle">
                    <i class="fas fa-bars"></i>
                </div>
                <ul class="nav-links" id="navLinks">
                    <li><a href="#accueil">Accueil</a></li>
                    <li><a href="#apropos">À propos</a></li>
                    <li><a href="#menu">Menu</a></li>
                    <li><a href="#galerie">Galerie</a></li>
                    <li><a href="#contact">Contact</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="accueil">
        <div class="container">
            <div class="hero-content">
                <h1>Bienvenue au B.A.G. Café</h1>
                <p>Votre café de quartier chaleureux au cœur de Montréal</p>
                <a href="#menu" class="btn">Découvrir notre menu</a>
            </div>
        </div>
    </section>

    <!-- À propos -->
    <section class="about" id="apropos">
        <div class="container">
            <div class="about-content">
                <h2>Notre Histoire</h2>
                <p>B.A.G. Café est un établissement chaleureux situé au 4107A rue Saint-Denis, au cœur du Plateau Mont-Royal à Montréal. Depuis notre ouverture, nous nous engageons à offrir à nos clients une expérience caféinée exceptionnelle dans un cadre convivial et accueillant.</p>
                <p>Notre équipe passionnée sélectionne soigneusement les meilleurs grains de café et prépare chaque boisson avec attention et expertise. Que vous soyez un habitué ou un nouveau visiteur, nous vous promettons un moment de détente et de plaisir.</p>
                <p>Au B.A.G. Café, nous croyons qu'un bon café peut transformer votre journée. Venez nous rendre visite et découvrez pourquoi nous sommes devenus le café préféré du quartier.</p>
                <a href="#contact" class="btn">Nous rendre visite</a>
            </div>
            <div class="about-image">
                <img src="https://images.unsplash.com/photo-1554118811-1e0d58224f24?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80" alt="Intérieur du B.A.G. Café">
            </div>
        </div>
    </section>

    <!-- Menu -->
    <section class="menu" id="menu">
        <div class="container">
            <h2>Notre Menu</h2>
            <div class="menu-categories">
                <button class="category-btn active" data-category="cafe">Cafés</button>
                <button class="category-btn" data-category="the">Thés</button>
                <button class="category-btn" data-category="viennoiseries">Viennoiseries</button>
                <button class="category-btn" data-category="sandwichs">Sandwichs</button>
            </div>
            <div class="menu-items" id="menuItems">
                <!-- Les éléments du menu seront générés par JavaScript -->
            </div>
        </div>
    </section>

    <!-- Galerie -->
    <section class="gallery" id="galerie">
        <div class="container">
            <h2>Notre Espace</h2>
            <div class="gallery-grid">
                <div class="gallery-item">
                    <img src="https://images.unsplash.com/photo-1445116572660-236099ec97a0?ixlib=rb-1.2.1&auto=format&fit=crop&w=1351&q=80" alt="Espace intérieur du café">
                </div>
                <div class="gallery-item">
                    <img src="https://images.unsplash.com/photo-1495474472287-4d71bcdd2085?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80" alt="Préparation du café">
                </div>
                <div class="gallery-item">
                    <img src="https://images.unsplash.com/photo-1559925393-8be0ec4767c8?ixlib=rb-1.2.1&auto=format&fit=crop&w=1351&q=80" alt="Notre équipe">
                </div>
                <div class="gallery-item">
                    <img src="https://images.unsplash.com/photo-1561047029-3000c68339ca?ixlib=rb-1.2.1&auto=format&fit=crop&w=1347&q=80" alt="Nos spécialités">
                </div>
            </div>
        </div>
    </section>

    <!-- Contact -->
    <section class="contact" id="contact">
        <div class="container">
            <h2>Contactez-nous</h2>
            <div class="contact-container">
                <div class="contact-info">
                    <div class="contact-details">
                        <h3>Nos coordonnées</h3>
                        <div class="contact-detail">
                            <i class="fas fa-map-marker-alt"></i>
                            <p>4107A rue Saint-Denis, Montréal, QC, Canada</p>
                        </div>
                        <div class="contact-detail">
                            <i class="fas fa-phone"></i>
                            <p>(514) 123-4567</p>
                        </div>
                        <div class="contact-detail">
                            <i class="fas fa-envelope"></i>
                            <p>info@bagcafe.com</p>
                        </div>
                        <div class="contact-detail">
                            <i class="fas fa-clock"></i>
                            <p>Lun-Ven: 7h00 - 20h00<br>Sam-Dim: 8h00 - 18h00</p>
                        </div>
                    </div>
                    <div class="map">
                        <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d2794.391284365719!2d-73.57072268443993!3d45.52688897910164!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x4cc91bd2c5b5b5b5%3A0x5b5b5b5b5b5b5b5b!2s4107A%20Rue%20Saint-Denis%2C%20Montr%C3%A9al%2C%20QC%20H2W%202M7!5e0!3m2!1sfr!2sca!4v1620000000000!5m2!1sfr!2sca" width="100%" height="300" style="border:0; border-radius: 10px;" allowfullscreen="" loading="lazy"></iframe>
                    </div>
                </div>
                <div class="contact-form">
                    <h3>Envoyez-nous un message</h3>
                    <form id="contactForm">
                        <div class="form-group">
                            <label for="name">Nom</label>
                            <input type="text" id="name" name="name" required>
                        </div>
                        <div class="form-group">
                            <label for="email">Email</label>
                            <input type="email" id="email" name="email" required>
                        </div>
                        <div class="form-group">
                            <label for="message">Message</label>
                            <textarea id="message" name="message" required></textarea>
                        </div>
                        <button type="submit" class="btn">Envoyer</button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-section">
                    <h3>B.A.G. Café</h3>
                    <p>Votre café de quartier chaleureux au cœur de Montréal. Nous nous engageons à offrir les meilleurs cafés et une expérience unique à chaque visite.</p>
                </div>
                <div class="footer-section">
                    <h3>Liens rapides</h3>
                    <ul class="footer-links">
                        <li><a href="#accueil">Accueil</a></li>
                        <li><a href="#apropos">À propos</a></li>
                        <li><a href="#menu">Menu</a></li>
                        <li><a href="#galerie">Galerie</a></li>
                        <li><a href="#contact">Contact</a></li>
                    </ul>
                </div>
                <div class="footer-section">
                    <h3>Contact</h3>
                    <ul class="footer-links">
                        <li><i class="fas fa-map-marker-alt"></i> 4107A rue Saint-Denis, Montréal</li>
                        <li><i class="fas fa-phone"></i> (514) 123-4567</li>
                        <li><i class="fas fa-envelope"></i> info@bagcafe.com</li>
                    </ul>
                </div>
                <div class="footer-section">
                    <h3>Suivez-nous</h3>
                    <div class="social-links">
                        <a href="#"><i class="fab fa-facebook-f"></i></a>
                        <a href="#"><i class="fab fa-instagram"></i></a>
                        <a href="#"><i class="fab fa-twitter"></i></a>
                    </div>
                </div>
            </div>
            <div class="copyright">
                <p>&copy; 2023 B.A.G. Café. Tous droits réservés.</p>
            </div>
        </div>
    </footer>

    <script>
        // Menu mobile toggle
        const menuToggle = document.getElementById('menuToggle');
        const navLinks = document.getElementById('navLinks');

        menuToggle.addEventListener('click', () => {
            navLinks.classList.toggle('active');
        });

        // Gestion des catégories du menu
        const categoryButtons = document.querySelectorAll('.category-btn');
        const menuItemsContainer = document.getElementById('menuItems');

        // Données du menu (basées sur les informations typiques d'un café)
        const menuData = {
            cafe: [
                { name: "Espresso", price: "$3.50", description: "Un espresso riche et corsé" },
                { name: "Café filtre", price: "$2.75", description: "Notre café filtre de la journée" },
                { name: "Cappuccino", price: "$4.25", description: "Espresso, lait vapeur et mousse de lait" },
                { name: "Latte", price: "$4.75", description: "Espresso avec du lait vapeur crémeux" },
                { name: "Americano", price: "$3.75", description: "Espresso allongé avec de l'eau chaude" },
                { name: "Macchiato", price: "$3.95", description: "Espresso avec une touche de mousse de lait" }
            ],
            the: [
                { name: "Thé vert", price: "$3.25", description: "Thé vert de qualité supérieure" },
                { name: "Thé noir", price: "$3.25", description: "Thé noir robuste et aromatique" },
                { name: "Thé chai", price: "$4.50", description: "Mélange d'épices et de thé noir" },
                { name: "Infusion", price: "$3.00", description: "Infusion aux fruits ou aux herbes" }
            ],
            viennoiseries: [
                { name: "Croissant", price: "$3.25", description: "Croissant beurré et feuilleté" },
                { name: "Pain au chocolat", price: "$3.75", description: "Viennoiserie au chocolat" },
                { name: "Chausson aux pommes", price: "$4.00", description: "Pâte feuilletée garnie de compote de pommes" },
                { name: "Muffin", price: "$3.50", description: "Muffin maison du jour" },
                { name: "Scone", price: "$3.25", description: "Scone aux fruits ou nature" }
            ],
            sandwichs: [
                { name: "Sandwich jambon-fromage", price: "$7.50", description: "Jambon, fromage et légumes frais" },
                { name: "Panini poulet", price: "$8.75", description: "Poulet grillé, pesto et mozzarella" },
                { name: "Végétarien", price: "$7.25", description: "Légumes frais, fromage et hummus" },
                { name: "Club sandwich", price: "$9.50", description: "Poulet, bacon, laitue et tomate" }
            ]
        };

        // Fonction pour afficher les éléments du menu
        function displayMenuItems(category) {
            menuItemsContainer.innerHTML = '';
            
            menuData[category].forEach(item => {
                const menuItem = document.createElement('div');
                menuItem.className = 'menu-item';
                menuItem.innerHTML = `
                    <h3>${item.name} <span class="price">${item.price}</span></h3>
                    <p>${item.description}</p>
                `;
                menuItemsContainer.appendChild(menuItem);
            });
        }

        // Initialisation avec la catégorie café
        displayMenuItems('cafe');

        // Gestion des clics sur les boutons de catégorie
        categoryButtons.forEach(button => {
            button.addEventListener('click', () => {
                // Retirer la classe active de tous les boutons
                categoryButtons.forEach(btn => btn.classList.remove('active'));
                // Ajouter la classe active au bouton cliqué
                button.classList.add('active');
                // Afficher les éléments de la catégorie sélectionnée
                const category = button.getAttribute('data-category');
                displayMenuItems(category);
            });
        });

        // Gestion du formulaire de contact
        const contactForm = document.getElementById('contactForm');
        contactForm.addEventListener('submit', (e) => {
            e.preventDefault();
            alert('Merci pour votre message! Nous vous répondrons dans les plus brefs délais.');
            contactForm.reset();
        });

        // Animation au défilement
        window.addEventListener('scroll', () => {
            const header = document.querySelector('header');
            if (window.scrollY > 100) {
                header.style.backgroundColor = 'rgba(255, 255, 255, 0.95)';
            } else {
                header.style.backgroundColor = 'var(--blanc)';
            }
        });
    </script>
</body>
</html>
