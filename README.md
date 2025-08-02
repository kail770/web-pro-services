<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Web Pro Services Avancés 2025</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: #1dbf73;
            --primary-dark: #19a463;
            --accent: #ff5722;
            --light: #f7f9fa;
            --dark: #404145;
            --gray: #eaeaea;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: var(--light);
            color: var(--dark);
            line-height: 1.6;
            overflow-x: hidden;
        }
        
        /* Header */
        header {
            background-color: white;
            box-shadow: 0 2px 15px rgba(0,0,0,0.1);
            position: sticky;
            top: 0;
            z-index: 1000;
            padding: 10px 0;
        }
        
        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 15px;
        }
        
        .navbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
        }
        
        .logo {
            font-size: 1.8rem;
            font-weight: 700;
            color: var(--primary);
            display: flex;
            align-items: center;
        }
        
        .logo i {
            margin-right: 10px;
            font-size: 2rem;
            color: var(--accent);
        }
        
        .nav-links {
            display: flex;
            list-style: none;
            flex-wrap: wrap;
        }
        
        .nav-links li {
            margin: 5px 10px;
        }
        
        .nav-links a {
            text-decoration: none;
            color: var(--dark);
            font-weight: 500;
            padding: 8px 12px;
            border-radius: 5px;
            transition: all 0.3s;
            position: relative;
        }
        
        .nav-links a:hover {
            color: var(--primary);
            background-color: rgba(29, 191, 115, 0.1);
        }
        
        .nav-links a:after {
            content: '';
            position: absolute;
            width: 0;
            height: 2px;
            bottom: 0;
            left: 0;
            background-color: var(--primary);
            transition: width 0.3s;
        }
        
        .nav-links a:hover:after {
            width: 100%;
        }
        
        .btn {
            display: inline-block;
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
            color: white;
            padding: 12px 25px;
            border-radius: 30px;
            text-decoration: none;
            font-weight: 600;
            transition: all 0.3s;
            text-align: center;
            border: none;
            cursor: pointer;
            box-shadow: 0 4px 10px rgba(29, 191, 115, 0.3);
        }
        
        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 6px 15px rgba(29, 191, 115, 0.4);
        }
        
        .btn-accent {
            background: linear-gradient(135deg, var(--accent) 0%, #e64a19 100%);
            box-shadow: 0 4px 10px rgba(255, 87, 34, 0.3);
        }
        
        .btn-accent:hover {
            box-shadow: 0 6px 15px rgba(255, 87, 34, 0.4);
        }
        
        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, rgba(29,191,115,0.1) 0%, rgba(255,255,255,0.8) 100%), url('https://images.unsplash.com/photo-1467232004584-a241de8bcf5d?ixlib=rb-4.0.3&auto=format&fit=crop&w=1950&q=80') center/cover no-repeat;
            padding: 120px 0 100px;
            text-align: center;
            position: relative;
            overflow: hidden;
        }
        
        .hero-content {
            position: relative;
            z-index: 2;
            max-width: 800px;
            margin: 0 auto;
        }
        
        .hero h1 {
            font-size: 2.8rem;
            margin-bottom: 20px;
            color: var(--primary);
            line-height: 1.2;
            text-shadow: 1px 1px 3px rgba(0,0,0,0.1);
        }
        
        .hero p {
            font-size: 1.2rem;
            margin: 0 auto 40px;
            color: var(--dark);
            max-width: 600px;
        }
        
        .hero-buttons {
            display: flex;
            justify-content: center;
            gap: 20px;
            flex-wrap: wrap;
            margin-top: 30px;
        }
        
        .year-badge {
            display: inline-block;
            background-color: var(--accent);
            color: white;
            padding: 5px 15px;
            border-radius: 20px;
            font-weight: 600;
            margin-bottom: 20px;
            font-size: 1.1rem;
        }
        
        /* Sections communes */
        .section {
            padding: 80px 0;
        }
        
        .section-title {
            text-align: center;
            margin-bottom: 50px;
            font-size: 2.2rem;
            color: var(--primary);
            position: relative;
            padding-bottom: 15px;
        }
        
        .section-title:after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 80px;
            height: 4px;
            background: linear-gradient(90deg, var(--primary) 0%, var(--accent) 100%);
            border-radius: 2px;
        }
        
        .section-subtitle {
            text-align: center;
            max-width: 700px;
            margin: 0 auto 50px;
            font-size: 1.1rem;
            color: var(--dark);
        }
        
        /* Cards */
        .cards-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 30px;
        }
        
        .card {
            background: white;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 10px 20px rgba(0,0,0,0.05);
            transition: all 0.4s;
            display: flex;
            flex-direction: column;
            height: 100%;
            border: 1px solid var(--gray);
        }
        
        .card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0,0,0,0.1);
        }
        
        .card-header {
            padding: 25px 20px;
            background-color: rgba(29, 191, 115, 0.05);
            border-bottom: 1px solid var(--gray);
            min-height: 120px;
            display: flex;
            flex-direction: column;
            justify-content: center;
        }
        
        .card-badge {
            display: inline-block;
            padding: 5px 15px;
            border-radius: 20px;
            font-weight: 600;
            font-size: 0.9rem;
            margin-bottom: 15px;
            align-self: flex-start;
        }
        
        .badge-new {
            background-color: var(--primary);
            color: white;
        }
        
        .badge-popular {
            background: linear-gradient(90deg, #ff9a00, #ff5722);
            color: white;
        }
        
        .badge-exclusive {
            background: linear-gradient(90deg, #9c27b0, #673ab7);
            color: white;
        }
        
        .card-body {
            padding: 25px 20px;
            flex-grow: 1;
            display: flex;
            flex-direction: column;
        }
        
        .card-footer {
            padding: 0 20px 25px;
        }
        
        .commission {
            display: inline-block;
            background-color: rgba(29, 191, 115, 0.1);
            color: var(--primary-dark);
            padding: 5px 15px;
            border-radius: 20px;
            font-size: 0.9rem;
            margin: 10px 0;
            font-weight: 600;
        }
        
        .cookie {
            display: flex;
            align-items: center;
            margin: 15px 0;
            font-size: 0.9rem;
            color: #666;
        }
        
        .cookie i {
            margin-right: 8px;
            color: var(--primary);
        }
        
        /* Top Offers Section */
        .top-offers {
            background-color: rgba(29, 191, 115, 0.03);
        }
        
        /* Ebook Section */
        .ebook-section {
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
            color: white;
            text-align: center;
            padding: 80px 0;
            position: relative;
            overflow: hidden;
        }
        
        .ebook-section:before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(255,255,255,0.1) 0%, rgba(255,255,255,0) 70%);
            z-index: 1;
        }
        
        .ebook-content {
            position: relative;
            z-index: 2;
            max-width: 700px;
            margin: 0 auto;
        }
        
        /* Footer */
        footer {
            background-color: #222325;
            color: white;
            padding: 70px 0 30px;
        }
        
        .footer-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 40px;
            margin-bottom: 40px;
        }
        
        .footer-col h3 {
            margin-bottom: 25px;
            font-size: 1.3rem;
            color: var(--primary);
            position: relative;
            padding-bottom: 10px;
        }
        
        .footer-col h3:after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 40px;
            height: 3px;
            background-color: var(--accent);
        }
        
        .footer-col ul {
            list-style: none;
        }
        
        .footer-col ul li {
            margin-bottom: 12px;
        }
        
        .footer-col a {
            color: #ddd;
            text-decoration: none;
            transition: color 0.3s;
            display: flex;
            align-items: center;
        }
        
        .footer-col a i {
            margin-right: 10px;
            width: 20px;
            text-align: center;
        }
        
        .footer-col a:hover {
            color: var(--primary);
        }
        
        .disclaimer {
            text-align: center;
            padding: 15px;
            background-color: #ffecb3;
            color: #333;
            margin: 40px auto 0;
            border-radius: 8px;
            font-size: 0.9rem;
            max-width: 800px;
        }
        
        .copyright {
            text-align: center;
            padding-top: 30px;
            margin-top: 30px;
            font-size: 0.9rem;
            color: #aaa;
            border-top: 1px solid #444;
        }
        
        .social-links {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-top: 30px;
        }
        
        .social-links a {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            width: 50px;
            height: 50px;
            background-color: #333;
            border-radius: 50%;
            color: white;
            font-size: 1.4rem;
            transition: all 0.3s;
        }
        
        .social-links a:hover {
            transform: translateY(-5px);
            background-color: var(--primary);
        }
        
        /* Responsive */
        @media (max-width: 768px) {
            .navbar {
                flex-direction: column;
                text-align: center;
            }
            
            .nav-links {
                margin-top: 20px;
                justify-content: center;
            }
            
            .hero h1 {
                font-size: 2.2rem;
            }
            
            .hero-buttons {
                flex-direction: column;
                align-items: center;
            }
            
            .hero-buttons .btn {
                width: 100%;
                max-width: 300px;
                margin-bottom: 15px;
            }
            
            .section {
                padding: 60px 0;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container">
            <nav class="navbar">
                <div class="logo">
                    <i class="fas fa-rocket"></i>
                    Web Pro Services Avancés
                </div>
                <ul class="nav-links">
                    <li><a href="#accueil">Accueil</a></li>
                    <li><a href="#programmes">Programmes</a></li>
                    <li><a href="#top-offres">Top offres</a></li>
                    <li><a href="#blog">Blog</a></li>
                    <li><a href="#contact">Contact</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="accueil">
        <div class="container hero-content">
            <span class="year-badge">2025</span>
            <h1>Services Professionnels pour Votre Business Digital</h1>
            <p>Trouvez les meilleurs freelances et services en ligne pour propulser votre entreprise</p>
            <div class="hero-buttons">
                <a href="https://www.fiverr.com/?utm_source=1130281&utm_medium=cx_affiliate&utm_campaign=_bus-y&afp=&cxd_token=1130281_41667297&show_join=true" class="btn" target="_blank">Explorer Fiverr</a>
                <a href="#ebook" class="btn btn-accent">Télécharger l'ebook</a>
            </div>
        </div>
    </section>

    <!-- Programmes Section -->
    <section class="section" id="programmes">
        <div class="container">
            <h2 class="section-title">Nos Programmes Partenaires</h2>
            <p class="section-subtitle">Découvrez nos programmes partenaires sélectionnés pour leur qualité et leur potentiel de revenus</p>
            
            <div class="cards-grid">
                <!-- Marketplace -->
                <div class="card">
                    <div class="card-header">
                        <span class="card-badge badge-popular">Populaire</span>
                        <h3>Marketplace</h3>
                    </div>
                    <div class="card-body">
                        <p>Plateforme leader de services digitaux avec des milliers de freelancers qualifiés</p>
                        <div class="commission">Commission: Jusqu'à 30%</div>
                        <div class="cookie">
                            <i class="fas fa-cookie"></i> Délai cookie: 30 jours
                        </div>
                    </div>
                    <div class="card-footer">
                        <a href="https://go.fiverr.com/visit/?bta=1130281&brand=fiverrmarketplace" class="btn" target="_blank">Accéder au service</a>
                    </div>
                </div>
                
                <!-- Fiverr Pro -->
                <div class="card">
                    <div class="card-header">
                        <span class="card-badge badge-exclusive">Exclusif</span>
                        <h3>Fiverr Pro</h3>
                    </div>
                    <div class="card-body">
                        <p>Services premium par des freelancers vérifiés et experts dans leur domaine</p>
                        <div class="commission">Commission: Jusqu'à 25%</div>
                        <div class="cookie">
                            <i class="fas fa-cookie"></i> Délai cookie: 30 jours
                        </div>
                    </div>
                    <div class="card-footer">
                        <a href="https://go.fiverr.com/visit/?bta=1130281&brand=fp" class="btn" target="_blank">Accéder au service</a>
                    </div>
                </div>
                
                <!-- Logo Maker -->
                <div class="card">
                    <div class="card-header">
                        <span class="card-badge badge-new">Innovant</span>
                        <h3>Logo Maker</h3>
                    </div>
                    <div class="card-body">
                        <p>Créez un logo professionnel en quelques minutes grâce à notre outil intuitif</p>
                        <div class="commission">Commission: Jusqu'à 20%</div>
                        <div class="cookie">
                            <i class="fas fa-cookie"></i> Délai cookie: 30 jours
                        </div>
                    </div>
                    <div class="card-footer">
                        <a href="https://go.fiverr.com/visit/?bta=1130281&brand=logomaker" class="btn" target="_blank">Accéder au service</a>
                    </div>
                </div>
                
                <!-- Fiverr Affiliates -->
                <div class="card">
                    <div class="card-header">
                        <span class="card-badge badge-popular">Recommandé</span>
                        <h3>Programme d'Affiliation</h3>
                    </div>
                    <div class="card-body">
                        <p>Devenez partenaire et générez des revenus avec notre programme d'affiliation</p>
                        <div class="commission">Commission: Jusqu'à $150</div>
                        <div class="cookie">
                            <i class="fas fa-cookie"></i> Délai cookie: 30 jours
                        </div>
                    </div>
                    <div class="card-footer">
                        <a href="https://go.fiverr.com/visit/?bta=1130281&brand=fiverraffiliates" class="btn" target="_blank">Rejoindre le programme</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Top Offers Section -->
    <section class="section top-offers" id="top-offres">
        <div class="container">
            <h2 class="section-title">Top Offres du Moment</h2>
            <p class="section-subtitle">Découvrez nos offres les plus populaires et rentables</p>
            
            <div class="cards-grid">
                <!-- Ferpection -->
                <div class="card">
                    <div class="card-header">
                        <span class="card-badge badge-new">Nouveau</span>
                        <h3>Devenir Testeur</h3>
                    </div>
                    <div class="card-body">
                        <p>Gagnez de l'argent en testant des sites web et applications pour des entreprises</p>
                        <div class="commission">Commission: Variable</div>
                    </div>
                    <div class="card-footer">
                        <a href="https://ferpection.com/fr/devenir-testeur/" class="btn" target="_blank">Découvrir</a>
                    </div>
                </div>
                
                <!-- Replit -->
                <div class="card">
                    <div class="card-header">
                        <span class="card-badge badge-exclusive">Tech</span>
                        <h3>Plateforme de Codage</h3>
                    </div>
                    <div class="card-body">
                        <p>Environnement de développement collaboratif en ligne pour les développeurs</p>
                        <div class="commission">Commission: Par référence</div>
                    </div>
                    <div class="card-footer">
                        <a href="https://replit.com/refer/sadikiabdenbi72" class="btn" target="_blank">Essayer maintenant</a>
                    </div>
                </div>
                
                <!-- Fiverr Sub Affiliate -->
                <div class="card">
                    <div class="card-header">
                        <span class="card-badge badge-popular">Exclusif</span>
                        <h3>Sous-affiliation</h3>
                    </div>
                    <div class="card-body">
                        <p>Créez votre propre réseau d'affiliés et maximisez vos revenus</p>
                        <div class="commission">Commission: Jusqu'à $150</div>
                        <div class="cookie">
                            <i class="fas fa-cookie"></i> Délai cookie: 30 jours
                        </div>
                    </div>
                    <div class="card-footer">
                        <a href="https://go.fiverr.com/visit/?bta=1130281&brand=fiverraffiliates" class="btn" target="_blank">Rejoindre</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Ebook Section -->
    <section class="ebook-section" id="ebook">
        <div class="container ebook-content">
            <h2 class="section-title">Guide Complet Fiverr</h2>
            <p class="section-subtitle">Téléchargez notre ebook gratuit et apprenez à utiliser Fiverr comme un professionnel</p>
            
            <div style="max-width: 500px; margin: 0 auto;">
                <div style="background: white; border-radius: 10px; padding: 30px; box-shadow: 0 10px 30px rgba(0,0,0,0.15);">
                    <div style="text-align: center; margin-bottom: 25px;">
                        <i class="fas fa-book" style="font-size: 3rem; color: var(--primary);"></i>
                        <h3 style="margin: 15px 0; color: var(--dark);">Comment trouver le freelance parfait sur Fiverr</h3>
                    </div>
                    
                    <ul style="list-style: none; margin-bottom: 30px;">
                        <li style="padding: 10px 0; border-bottom: 1px dashed #eee; display: flex; align-items: center;">
                            <i class="fas fa-check-circle" style="color: var(--primary); margin-right: 10px;"></i>
                            Choisir le bon prestataire
                        </li>
                        <li style="padding: 10px 0; border-bottom: 1px dashed #eee; display: flex; align-items: center;">
                            <i class="fas fa-check-circle" style="color: var(--primary); margin-right: 10px;"></i>
                            Négocier efficacement
                        </li>
                        <li style="padding: 10px 0; border-bottom: 1px dashed #eee; display: flex; align-items: center;">
                            <i class="fas fa-check-circle" style="color: var(--primary); margin-right: 10px;"></i>
                            Gérer les livrables
                        </li>
                        <li style="padding: 10px 0; display: flex; align-items: center;">
                            <i class="fas fa-check-circle" style="color: var(--primary); margin-right: 10px;"></i>
                            Obtenir des résultats exceptionnels
                        </li>
                    </ul>
                    
                    <a href="#download" class="btn btn-accent" id="download-ebook" style="width: 100%;">
                        <i class="fas fa-download"></i> Télécharger l'ebook (PDF)
                    </a>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-grid">
                <div class="footer-col">
                    <h3>Web Pro Services</h3>
                    <p style="margin-bottom: 20px;">Votre partenaire pour les services digitaux professionnels depuis 2025.</p>
                    <div class="social-links">
                        <a href="#" target="_blank"><i class="fab fa-facebook-f"></i></a>
                        <a href="#" target="_blank"><i class="fab fa-twitter"></i></a>
                        <a href="#" target="_blank"><i class="fab fa-instagram"></i></a>
                        <a href="#" target="_blank"><i class="fab fa-linkedin-in"></i></a>
                        <a href="#" target="_blank"><i class="fab fa-pinterest"></i></a>
                    </div>
                </div>
                
                <div class="footer-col">
                    <h3>Navigation</h3>
                    <ul>
                        <li><a href="#accueil"><i class="fas fa-home"></i> Accueil</a></li>
                        <li><a href="#programmes"><i class="fas fa-list"></i> Programmes</a></li>
                        <li><a href="#top-offres"><i class="fas fa-star"></i> Top offres</a></li>
                        <li><a href="#blog"><i class="fas fa-blog"></i> Blog</a></li>
                        <li><a href="#contact"><i class="fas fa-envelope"></i> Contact</a></li>
                    </ul>
                </div>
                
                <div class="footer-col">
                    <h3>Légal</h3>
                    <ul>
                        <li><a href="#"><i class="fas fa-balance-scale"></i> Mentions légales</a></li>
                        <li><a href="#"><i class="fas fa-shield-alt"></i> Politique de confidentialité</a></li>
                        <li><a href="#"><i class="fas fa-cookie-bite"></i> Politique cookies</a></li>
                    </ul>
                </div>
                
                <div class="footer-col">
                    <h3>Contact</h3>
                    <ul>
                        <li><a href="mailto:contact@webproservices.fr">
                            <i class="fas fa-envelope"></i> contact@webproservices.fr
                        </a></li>
                        <li><a href="#">
                            <i class="fas fa-map-marker-alt"></i> Paris, France
                        </a></li>
                        <li><a href="#">
                            <i class="fas fa-phone"></i> +33 1 23 45 67 89
                        </a></li>
                    </ul>
                </div>
            </div>
            
            <div class="disclaimer">
                ⚠️ Ce site contient des liens affiliés générant une commission pour notre entreprise, sans coût supplémentaire pour vous.
            </div>
            
            <div class="copyright">
                &copy; 2025 Web Pro Services Avancés. Tous droits réservés.
            </div>
        </div>
    </footer>

    <script>
        // Animation pour le téléchargement de l'ebook
        document.getElementById('download-ebook').addEventListener('click', function(e) {
            e.preventDefault();
            alert("Merci pour votre intérêt ! L'ebook 'Comment trouver le freelance parfait sur Fiverr' a été envoyé à votre navigateur.");
            // En production, vous pourriez rediriger vers un vrai PDF
            // window.location.href = "chemin/vers/ebook.pdf";
        });

        // Animation des cartes au défilement
        const cards = document.querySelectorAll('.card');
        
        function animateCards() {
            cards.forEach(card => {
                const cardPosition = card.getBoundingClientRect().top;
                const screenPosition = window.innerHeight * 0.8;
                
                if(cardPosition < screenPosition) {
                    card.style.opacity = '1';
                    card.style.transform = 'translateY(0)';
                }
            });
        }

        // Initialiser les animations
        window.addEventListener('scroll', animateCards);
        
        // Appliquer les styles initiaux pour l'animation
        cards.forEach(card => {
            card.style.opacity = '0';
            card.style.transform = 'translateY(30px)';
            card.style.transition = 'opacity 0.6s ease, transform 0.6s ease';
        });
        
        // Lancer une première fois au chargement
        window.addEventListener('load', animateCards);
    </script>
</body>
</html>
