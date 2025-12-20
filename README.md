[Uploading index.html…]()
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BarberShop Elite - Sistema de Turnos Profesional</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- FullCalendar CSS -->
    <link href='https://cdn.jsdelivr.net/npm/fullcalendar@5.11.3/main.min.css' rel='stylesheet' />
    <!-- Flatpickr para selector de fecha en español -->
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/flatpickr/dist/flatpickr.min.css">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/flatpickr/dist/themes/material_blue.css">
    
    <style>
        /* ============================================ */
        /* VARIABLES Y CONFIGURACIÓN BASE */
        /* ============================================ */
        :root {
            --primary-black: #0d0d0d;
            --secondary-black: #1a1a1a;
            --gold: #d4af37;
            --light-gold: #f4e4a6;
            --dark-gold: #b8941c;
            --white: #ffffff;
            --light-gray: #f8f9fa;
            --medium-gray: #e9ecef;
            --dark-gray: #6c757d;
            --success: #28a745;
            --success-hover: #218838;
            --danger: #dc3545;
            --danger-hover: #c82333;
            --warning: #ffc107;
            --warning-hover: #e0a800;
            --info: #17a2b8;
            --info-hover: #138496;
            --shadow-light: 0 2px 12px rgba(0, 0, 0, 0.08);
            --shadow-medium: 0 4px 20px rgba(0, 0, 0, 0.12);
            --shadow-heavy: 0 8px 30px rgba(0, 0, 0, 0.15);
            --border-radius-sm: 6px;
            --border-radius-md: 10px;
            --border-radius-lg: 16px;
            --transition-fast: 0.2s ease;
            --transition-normal: 0.3s ease;
            --transition-slow: 0.5s ease;
        }
        
        /* ============================================ */
        /* RESET Y ESTILOS BASE - MEJORADOS PARA IMPRESIÓN */
        /* ============================================ */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', 'Roboto', 'Helvetica Neue', Arial, sans-serif;
        }
        
        body {
            background-color: var(--light-gray);
            color: var(--primary-black);
            line-height: 1.7;
            -webkit-font-smoothing: antialiased;
            -moz-osx-font-smoothing: grayscale;
            transition: all 0.3s ease;
        }
        
        body.calendar-open {
            overflow: hidden !important;
            position: fixed;
            width: 100%;
            height: 100%;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        /* ============================================ */
        /* HEADER Y NAVEGACIÓN */
        /* ============================================ */
        header {
            background: linear-gradient(135deg, var(--primary-black) 0%, var(--secondary-black) 100%);
            color: var(--white);
            padding: 1rem 0;
            box-shadow: var(--shadow-medium);
            position: sticky;
            top: 0;
            z-index: 1000;
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: relative;
        }
        
        .logo {
            display: flex;
            align-items: center;
            gap: 12px;
            transition: transform var(--transition-normal);
        }
        
        .logo:hover {
            transform: translateY(-2px);
        }
        
        .logo i {
            color: var(--gold);
            font-size: 2.2rem;
            filter: drop-shadow(0 2px 4px rgba(212, 175, 55, 0.3));
        }
        
        .logo h1 {
            font-size: 1.9rem;
            font-weight: 800;
            letter-spacing: -0.5px;
        }
        
        .logo span {
            color: var(--gold);
            background: linear-gradient(45deg, var(--gold), var(--light-gold));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        
        nav ul {
            display: flex;
            list-style: none;
            gap: 2rem;
        }
        
        nav a {
            color: var(--white);
            text-decoration: none;
            font-weight: 600;
            transition: all var(--transition-fast);
            display: flex;
            align-items: center;
            gap: 8px;
            padding: 8px 16px;
            border-radius: var(--border-radius-sm);
            position: relative;
            overflow: hidden;
        }
        
        nav a::before {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 0;
            height: 3px;
            background: var(--gold);
            transition: width var(--transition-normal);
        }
        
        nav a:hover::before {
            width: 100%;
        }
        
        nav a:hover {
            color: var(--light-gold);
            background: rgba(255, 255, 255, 0.05);
        }
        
        nav a i {
            font-size: 1.1rem;
        }
        
        /* ============================================ */
        /* HERO SECTION */
        /* ============================================ */
        .hero {
            background: linear-gradient(rgba(13, 13, 13, 0.85), rgba(26, 26, 26, 0.9)), 
                        url('https://images.unsplash.com/photo-1585747860715-2ba37e788b70?ixlib=rb-1.2.1&auto=format&fit=crop&w=1600&q=80') no-repeat center center/cover;
            color: var(--white);
            padding: 6rem 0;
            text-align: center;
            position: relative;
            overflow: hidden;
        }
        
        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: radial-gradient(circle at 50% 50%, transparent 30%, rgba(0,0,0,0.7) 100%);
        }
        
        .hero-content {
            max-width: 800px;
            margin: 0 auto;
            position: relative;
            z-index: 1;
        }
        
        .hero h2 {
            font-size: 3.2rem;
            margin-bottom: 1.5rem;
            font-weight: 800;
            line-height: 1.2;
            text-shadow: 0 2px 10px rgba(0,0,0,0.3);
            animation: fadeInUp 0.8s ease;
        }
        
        .hero p {
            font-size: 1.3rem;
            margin-bottom: 2.5rem;
            color: var(--light-gold);
            opacity: 0.9;
            animation: fadeInUp 0.8s ease 0.2s both;
        }
        
        /* ============================================ */
        /* BOTONES - MEJORADOS PARA IMPRESIÓN */
        /* ============================================ */
        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            background: linear-gradient(135deg, var(--gold) 0%, var(--dark-gold) 100%);
            color: var(--primary-black);
            padding: 1rem 2.5rem;
            border-radius: var(--border-radius-md);
            text-decoration: none;
            font-weight: 700;
            transition: all var(--transition-normal);
            border: none;
            cursor: pointer;
            box-shadow: var(--shadow-light);
            position: relative;
            overflow: hidden;
            font-size: 1.1rem;
        }
        
        .btn::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
            transition: left 0.6s;
        }
        
        .btn:hover::before {
            left: 100%;
        }
        
        .btn:hover {
            transform: translateY(-3px);
            box-shadow: var(--shadow-medium);
            background: linear-gradient(135deg, var(--light-gold) 0%, var(--gold) 100%);
        }
        
        .btn:active {
            transform: translateY(-1px);
        }
        
        .btn-secondary {
            background: linear-gradient(135deg, var(--secondary-black) 0%, var(--primary-black) 100%);
            color: var(--white);
        }
        
        .btn-secondary:hover {
            background: linear-gradient(135deg, var(--primary-black) 0%, var(--secondary-black) 100%);
        }
        
        .btn-danger {
            background: linear-gradient(135deg, var(--danger) 0%, var(--danger-hover) 100%);
            color: var(--white);
        }
        
        .btn-danger:hover {
            background: linear-gradient(135deg, var(--danger-hover) 0%, var(--danger) 100%);
        }
        
        .btn-info {
            background: linear-gradient(135deg, var(--info) 0%, var(--info-hover) 100%);
            color: var(--white);
        }
        
        .btn-info:hover {
            background: linear-gradient(135deg, var(--info-hover) 0%, var(--info) 100%);
        }
        
        .btn-success {
            background: linear-gradient(135deg, var(--success) 0%, var(--success-hover) 100%);
            color: var(--white);
        }
        
        .btn-success:hover {
            background: linear-gradient(135deg, var(--success-hover) 0%, var(--success) 100%);
        }
        
        .btn-warning {
            background: linear-gradient(135deg, var(--warning) 0%, var(--warning-hover) 100%);
            color: var(--primary-black);
        }
        
        .btn-warning:hover {
            background: linear-gradient(135deg, var(--warning-hover) 0%, var(--warning) 100%);
        }
        
        .btn-block {
            width: 100%;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            padding: 1.2rem;
            font-size: 1.1rem;
            font-weight: 700;
            margin-top: 0.5rem;
            border: none;
        }
        
        .btn-small {
            padding: 0.6rem 1.2rem;
            font-size: 0.95rem;
            font-weight: 600;
            border-radius: var(--border-radius-sm);
            display: inline-flex;
            align-items: center;
            gap: 8px;
            transition: all var(--transition-fast);
        }
        
        .btn-small:hover {
            transform: translateY(-2px);
            box-shadow: var(--shadow-light);
        }
        
        /* ============================================ */
        /* SECCIÓN DE SERVICIOS */
        /* ============================================ */
        .services {
            padding: 6rem 0;
            background-color: var(--white);
            position: relative;
        }
        
        .services::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 4px;
            background: linear-gradient(90deg, var(--gold), var(--light-gold), var(--gold));
        }
        
        .section-title {
            text-align: center;
            margin-bottom: 4rem;
            animation: fadeIn 0.8s ease;
        }
        
        .section-title h2 {
            font-size: 2.8rem;
            color: var(--primary-black);
            margin-bottom: 1rem;
            position: relative;
            display: inline-block;
        }
        
        .section-title h2::after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
            width: 80px;
            height: 4px;
            background: var(--gold);
            border-radius: 2px;
        }
        
        .section-title p {
            color: var(--dark-gray);
            max-width: 700px;
            margin: 1.5rem auto 0;
            font-size: 1.1rem;
        }
        
        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2.5rem;
        }
        
        .service-card {
            background: var(--white);
            border-radius: var(--border-radius-md);
            padding: 2.5rem 2rem;
            text-align: center;
            transition: all var(--transition-normal);
            border: 1px solid var(--medium-gray);
            box-shadow: var(--shadow-light);
            position: relative;
            overflow: hidden;
            animation: fadeInUp 0.6s ease;
        }
        
        .service-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 4px;
            background: linear-gradient(90deg, var(--gold), var(--light-gold));
            transform: scaleX(0);
            transform-origin: left;
            transition: transform var(--transition-normal);
        }
        
        .service-card:hover::before {
            transform: scaleX(1);
        }
        
        .service-card:hover {
            transform: translateY(-8px);
            box-shadow: var(--shadow-medium);
            border-color: var(--gold);
        }
        
        .service-icon {
            font-size: 3rem;
            color: var(--gold);
            margin-bottom: 1.5rem;
            display: inline-block;
            transition: transform var(--transition-normal);
        }
        
        .service-card:hover .service-icon {
            transform: scale(1.1) rotate(5deg);
        }
        
        .service-card h3 {
            font-size: 1.6rem;
            margin-bottom: 1rem;
            color: var(--primary-black);
        }
        
        .service-card p {
            color: var(--dark-gray);
            line-height: 1.6;
        }
        
        /* ============================================ */
        /* MODALES - MEJORADOS PARA EXPORTACIÓN */
        /* ============================================ */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.85);
            backdrop-filter: blur(4px);
            z-index: 2000;
            align-items: center;
            justify-content: center;
            animation: fadeIn 0.3s ease;
        }
        
        .modal-content {
            background: var(--white);
            border-radius: var(--border-radius-lg);
            width: 90%;
            max-width: 650px;
            padding: 3rem;
            position: relative;
            box-shadow: var(--shadow-heavy);
            animation: slideUp 0.4s ease;
            border: 1px solid var(--medium-gray);
            max-height: none;
            min-height: auto;
            overflow-y: auto;
        }
        
        .modal-content.long-content {
            max-height: calc(100vh - 100px);
            overflow-y: auto;
        }
        
        .modal-content::-webkit-scrollbar {
            width: 8px;
        }
        
        .modal-content::-webkit-scrollbar-track {
            background: var(--light-gray);
            border-radius: 4px;
        }
        
        .modal-content::-webkit-scrollbar-thumb {
            background: var(--gold);
            border-radius: 4px;
        }
        
        .close-modal {
            position: absolute;
            top: 1.5rem;
            right: 1.5rem;
            font-size: 1.8rem;
            cursor: pointer;
            color: var(--dark-gray);
            z-index: 1002;
            width: 40px;
            height: 40px;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 50%;
            transition: all var(--transition-fast);
        }
        
        .close-modal:hover {
            background: var(--light-gray);
            color: var(--danger);
            transform: rotate(90deg);
        }
        
        .modal-title {
            font-size: 2.2rem;
            margin-bottom: 2rem;
            color: var(--primary-black);
            text-align: center;
            position: relative;
            padding-bottom: 1rem;
        }
        
        .modal-title::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 100px;
            height: 3px;
            background: linear-gradient(90deg, var(--gold), var(--light-gold));
            border-radius: 2px;
        }
        
        /* ============================================ */
        /* CORRECCIÓN ESPECÍFICA PARA MODAL DE RESERVA */
        /* ============================================ */
        #reservationModal .modal-content {
            max-height: 85vh !important;
            overflow-y: auto !important;
            display: flex !important;
            flex-direction: column !important;
        }

        #reservationForm {
            flex: 1 !important;
            display: flex !important;
            flex-direction: column !important;
            min-height: 0 !important;
        }

        #reservationForm .btn-block {
            margin-top: auto !important;
            position: sticky !important;
            bottom: 0 !important;
            background-color: var(--white) !important;
            padding: 1.5rem !important;
            border-top: 1px solid var(--medium-gray) !important;
            margin-bottom: 0 !important;
        }

        /* Asegurar que todos los elementos del formulario sean visibles */
        #reservationForm .form-group {
            margin-bottom: 1.2rem !important;
        }

        /* Espacio adicional para el último elemento antes del botón */
        #appointmentTime {
            margin-bottom: 1.5rem !important;
        }

        /* Mejorar el scroll del modal */
        #reservationModal .modal-content::-webkit-scrollbar {
            width: 6px !important;
        }

        #reservationModal .modal-content::-webkit-scrollbar-track {
            background: transparent !important;
        }

        #reservationModal .modal-content::-webkit-scrollbar-thumb {
            background: var(--gold) !important;
            border-radius: 3px !important;
        }

        /* Para pantallas más pequeñas */
        @media (max-height: 700px) {
            #reservationModal .modal-content {
                max-height: 90vh !important;
            }
            
            #reservationForm .btn-block {
                padding: 1rem !important;
            }
        }

        /* Asegurar que el modal no se salga de la pantalla */
        .modal {
            align-items: flex-start !important;
            padding-top: 20px !important;
            padding-bottom: 20px !important;
            overflow-y: auto !important;
        }

        /* Mejora de visibilidad para horarios */
        #dateStatus {
            min-height: 50px !important;
            margin-top: 15px !important;
            padding: 10px !important;
            border-radius: var(--border-radius-sm) !important;
            background: var(--light-gray) !important;
            border-left: 3px solid var(--gold) !important;
        }

        #appointmentTime {
            max-height: 200px !important;
            overflow-y: auto !important;
        }

        #appointmentTime optgroup {
            font-weight: bold !important;
            color: var(--primary-black) !important;
            background: var(--light-gray) !important;
        }

        #appointmentTime option {
            padding: 8px 12px !important;
            border-bottom: 1px solid var(--medium-gray) !important;
        }

        #appointmentTime option:hover {
            background: var(--light-gold) !important;
        }
        
        /* ============================================ */
        /* FORMULARIOS */
        /* ============================================ */
        .form-group {
            margin-bottom: 1.8rem;
            position: relative;
        }
        
        .form-group label {
            display: block;
            margin-bottom: 0.6rem;
            font-weight: 600;
            color: var(--secondary-black);
            font-size: 1rem;
        }
        
        .form-control {
            width: 100%;
            padding: 1rem 1.2rem;
            border: 2px solid var(--medium-gray);
            border-radius: var(--border-radius-sm);
            font-size: 1rem;
            background-color: var(--white);
            transition: all var(--transition-fast);
            color: var(--primary-black);
        }
        
        .form-control:focus {
            border-color: var(--gold);
            outline: none;
            box-shadow: 0 0 0 3px rgba(212, 175, 55, 0.15);
        }
        
        .form-control:disabled {
            background-color: var(--light-gray);
            cursor: not-allowed;
            opacity: 0.7;
            border-color: var(--medium-gray);
        }
        
        .form-control::placeholder {
            color: var(--dark-gray);
            opacity: 0.7;
        }
        
        /* Selector de fecha */
        .date-picker-wrapper {
            position: relative;
        }
        
        .date-picker-wrapper .form-control {
            cursor: pointer;
            background-image: none;
            padding-right: 3.5rem;
        }
        
        .date-picker-wrapper i {
            position: absolute;
            right: 1.2rem;
            top: 50%;
            transform: translateY(-50%);
            color: var(--dark-gray);
            pointer-events: none;
            font-size: 1.2rem;
        }
        
        /* Fix para selects */
        select.form-control {
            appearance: none;
            background-image: url('data:image/svg+xml;charset=UTF-8,<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="%23d4af37" viewBox="0 0 24 24"><path d="M7 10l5 5 5-5z"/></svg>');
            background-repeat: no-repeat;
            background-position: right 1rem center;
            background-size: 20px;
            padding-right: 3.5rem;
        }
        
        .select-wrapper {
            position: relative;
        }
        
        /* ============================================ */
        /* PANEL DE ADMINISTRACIÓN */
        /* ============================================ */
        .admin-panel {
            display: none;
            padding: 4rem 0;
            background: linear-gradient(135deg, var(--light-gray) 0%, var(--white) 100%);
            min-height: 100vh;
        }
        
        .admin-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 2.5rem;
            padding-bottom: 1.5rem;
            border-bottom: 2px solid var(--medium-gray);
            flex-wrap: wrap;
            gap: 1.5rem;
        }
        
        .admin-title {
            font-size: 2.4rem;
            color: var(--primary-black);
            display: flex;
            align-items: center;
            gap: 12px;
        }
        
        .admin-title i {
            color: var(--gold);
        }
        
        .admin-actions {
            display: flex;
            gap: 1rem;
            flex-wrap: wrap;
        }
        
        /* ============================================ */
        /* CONFIGURACIÓN DE HORARIOS */
        /* ============================================ */
        .business-hours-section {
            background: var(--white);
            border-radius: var(--border-radius-lg);
            padding: 2rem;
            box-shadow: var(--shadow-medium);
            margin-bottom: 2.5rem;
            border: 1px solid var(--medium-gray);
        }
        
        .section-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 2rem;
            padding-bottom: 1.5rem;
            border-bottom: 2px solid var(--medium-gray);
            flex-wrap: wrap;
            gap: 1rem;
        }
        
        .section-header h3 {
            font-size: 1.8rem;
            color: var(--primary-black);
            display: flex;
            align-items: center;
            gap: 12px;
        }
        
        .hours-form {
            display: grid;
            gap: 2rem;
        }
        
        .global-settings {
            background: var(--light-gray);
            padding: 2rem;
            border-radius: var(--border-radius-md);
            margin-bottom: 1.5rem;
            border: 1px solid var(--medium-gray);
        }
        
        .form-row {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 1.5rem;
            align-items: end;
        }
        
        .day-hours-container {
            display: grid;
            gap: 1rem;
        }
        
        .day-hours {
            display: grid;
            grid-template-columns: 1fr repeat(2, minmax(120px, 1fr));
            gap: 1.5rem;
            padding: 1.2rem 1.5rem;
            background: var(--light-gray);
            border-radius: var(--border-radius-sm);
            align-items: center;
            transition: all var(--transition-fast);
            border: 1px solid transparent;
        }
        
        .day-hours:hover {
            background: var(--white);
            border-color: var(--medium-gray);
            transform: translateX(5px);
        }
        
        .day-hours:nth-child(even) {
            background: var(--white);
        }
        
        .day-label {
            display: flex;
            align-items: center;
            gap: 1rem;
            font-weight: 600;
            color: var(--secondary-black);
        }
        
        .day-label input[type="checkbox"] {
            width: 22px;
            height: 22px;
            cursor: pointer;
            accent-color: var(--gold);
        }
        
        .time-input {
            display: flex;
            flex-direction: column;
            gap: 0.5rem;
        }
        
        .time-input label {
            font-size: 0.9rem;
            color: var(--dark-gray);
            font-weight: 500;
        }
        
        /* ============================================ */
        /* CALENDARIO PROFESIONAL - FULLCALENDAR */
        /* ============================================ */
        .admin-calendar-section {
            background: var(--white);
            border-radius: var(--border-radius-lg);
            padding: 2rem;
            box-shadow: var(--shadow-medium);
            margin-top: 2rem;
            border: 1px solid var(--medium-gray);
        }
        
        .calendar-controls {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 1.5rem;
            margin-bottom: 2rem;
            padding-bottom: 1.5rem;
            border-bottom: 2px solid var(--medium-gray);
        }
        
        .view-toggle {
            display: flex;
            gap: 0.5rem;
            background: var(--light-gray);
            padding: 0.5rem;
            border-radius: var(--border-radius-sm);
        }
        
        .view-btn {
            padding: 0.6rem 1.2rem;
            background: transparent;
            border: 2px solid transparent;
            border-radius: var(--border-radius-sm);
            cursor: pointer;
            transition: all var(--transition-fast);
            font-weight: 600;
            color: var(--dark-gray);
        }
        
        .view-btn.active {
            background: var(--gold);
            color: var(--primary-black);
            border-color: var(--gold);
            box-shadow: var(--shadow-light);
        }
        
        .view-btn:hover:not(.active) {
            background: var(--white);
            color: var(--primary-black);
        }
        
        .calendar-stats {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 1.5rem;
            margin-top: 2.5rem;
            padding-top: 2rem;
            border-top: 2px solid var(--medium-gray);
        }
        
        .stat-card {
            background: var(--light-gray);
            padding: 1.5rem;
            border-radius: var(--border-radius-md);
            text-align: center;
            border-left: 4px solid var(--gold);
            transition: transform var(--transition-normal);
        }
        
        .stat-card:hover {
            transform: translateY(-5px);
            box-shadow: var(--shadow-light);
        }
        
        .stat-card h4 {
            color: var(--primary-black);
            margin-bottom: 0.8rem;
            font-size: 1rem;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }
        
        .stat-card p {
            color: var(--secondary-black);
            font-size: 1.8rem;
            font-weight: 700;
        }
        
        /* ============================================ */
        /* FULLCALENDAR CUSTOMIZATION */
        /* ============================================ */
        .fc {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            border-radius: var(--border-radius-md);
            overflow: hidden;
        }
        
        .fc .fc-toolbar-title {
            font-size: 1.6rem;
            color: var(--primary-black);
            font-weight: 700;
        }
        
        .fc .fc-button {
            background: var(--secondary-black);
            border-color: var(--secondary-black);
            transition: all var(--transition-fast);
            font-weight: 600;
            padding: 0.5rem 1.2rem;
            border-radius: var(--border-radius-sm);
        }
        
        .fc .fc-button-primary:not(:disabled).fc-button-active {
            background: var(--gold);
            border-color: var(--gold);
            color: var(--primary-black);
        }
        
        .fc .fc-button-primary:hover {
            background: var(--primary-black);
            border-color: var(--primary-black);
            transform: translateY(-2px);
        }
        
        .fc-event {
            border-radius: var(--border-radius-sm);
            border: none;
            padding: 8px 12px;
            font-size: 0.9rem;
            cursor: pointer;
            transition: all var(--transition-fast);
            box-shadow: 0 2px 6px rgba(0,0,0,0.1);
            border-left: 4px solid currentColor;
        }
        
        .fc-event:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
        }
        
        .fc-event.pending {
            background: var(--warning);
            color: var(--primary-black);
            border-left-color: var(--warning-hover);
        }
        
        .fc-event.confirmed {
            background: var(--success);
            color: white;
            border-left-color: var(--success-hover);
        }
        
        .fc-event.completed {
            background: var(--dark-gray);
            color: white;
            border-left-color: var(--secondary-black);
        }
        
        .fc-event.cancelled {
            background: var(--danger);
            color: white;
            border-left-color: var(--danger-hover);
        }
        
        .fc-timegrid-slot {
            height: 2.8em !important;
        }
        
        .fc-day-today {
            background: rgba(212, 175, 55, 0.08) !important;
        }
        
        /* ============================================ */
        /* MODAL DE DETALLES DEL TURNO - CORREGIDO */
        /* ============================================ */
        .appointment-details-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.85);
            backdrop-filter: blur(4px);
            z-index: 2001;
            align-items: center;
            justify-content: center;
            animation: fadeIn 0.3s ease;
        }
        
        .appointment-details-content {
            background: var(--white);
            border-radius: var(--border-radius-lg);
            width: 90%;
            max-width: 550px;
            padding: 2.5rem;
            position: relative;
            box-shadow: var(--shadow-heavy);
            animation: slideUp 0.4s ease;
            border: 1px solid var(--medium-gray);
            max-height: 85vh;
            overflow-y: auto;
        }
        
        .appointment-details-content .close-modal {
            position: absolute;
            top: 15px;
            right: 15px;
            z-index: 1001;
            background: var(--white);
            box-shadow: var(--shadow-light);
            width: 36px;
            height: 36px;
            font-size: 1.5rem;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 50%;
            transition: all var(--transition-fast);
        }
        
        .appointment-details-content .close-modal:hover {
            background: var(--light-gray);
            color: var(--danger);
            transform: rotate(90deg) scale(1.1);
        }
        
        .details-title {
            font-size: 1.8rem;
            margin-bottom: 2rem;
            color: var(--primary-black);
            text-align: center;
            padding-bottom: 1rem;
            border-bottom: 2px solid var(--gold);
        }
        
        .details-info {
            margin-bottom: 2rem;
            background: var(--light-gray);
            padding: 1.5rem;
            border-radius: var(--border-radius-md);
            border-left: 4px solid var(--gold);
        }
        
        .details-info p {
            margin-bottom: 1rem;
            display: flex;
            align-items: center;
            padding: 0.8rem 0;
            border-bottom: 1px solid rgba(0,0,0,0.1);
            flex-wrap: wrap;
        }
        
        .details-info p:last-child {
            border-bottom: none;
            margin-bottom: 0;
        }
        
        .details-info strong {
            min-width: 150px;
            color: var(--primary-black);
            font-weight: 700;
            margin-right: 1rem;
            margin-bottom: 0.3rem;
        }
        
        .details-info span {
            font-weight: 500;
        }
        
        .details-actions {
            display: flex;
            gap: 0.8rem;
            flex-wrap: wrap;
            justify-content: center;
            padding-top: 1rem;
            border-top: 2px solid var(--medium-gray);
        }
        
        /* Para pantallas más pequeñas */
        @media (max-width: 768px) {
            .appointment-details-content {
                width: 95%;
                padding: 2rem 1.5rem;
            }
            
            .details-info p {
                flex-direction: column;
                align-items: flex-start;
            }
            
            .details-info strong {
                min-width: auto;
                margin-bottom: 0.3rem;
                font-size: 0.95rem;
            }
            
            .details-actions {
                flex-direction: column;
            }
            
            .details-actions .btn-small {
                width: 100%;
                justify-content: center;
            }
        }
        
        /* ============================================ */
        /* BADGES DE ESTADO */
        /* ============================================ */
        .status-badge {
            display: inline-flex;
            align-items: center;
            gap: 6px;
            padding: 0.4rem 1rem;
            border-radius: 50px;
            font-size: 0.85rem;
            font-weight: 700;
            margin-left: 0.5rem;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }
        
        .status-pending {
            background: var(--warning);
            color: var(--primary-black);
        }
        
        .status-confirmed {
            background: var(--success);
            color: var(--white);
        }
        
        .status-completed {
            background: var(--dark-gray);
            color: var(--white);
        }
        
        .status-cancelled {
            background: var(--danger);
            color: var(--white);
        }
        
        /* ============================================ */
        /* ALERTAS Y NOTIFICACIONES */
        /* ============================================ */
        .alert {
            padding: 1.2rem 1.5rem;
            border-radius: var(--border-radius-md);
            margin-bottom: 1.5rem;
            display: none;
            animation: slideInRight 0.3s ease;
            border-left: 4px solid;
            box-shadow: var(--shadow-light);
        }
        
        .alert-success {
            background: #d4edda;
            color: #155724;
            border-left-color: #155724;
        }
        
        .alert-error {
            background: #f8d7da;
            color: #721c24;
            border-left-color: #721c24;
        }
        
        /* Notificación de nuevo turno */
        .new-appointment-notification {
            position: fixed;
            top: 30px;
            right: 30px;
            background: linear-gradient(135deg, var(--success) 0%, var(--success-hover) 100%);
            color: white;
            padding: 1.2rem 1.8rem;
            border-radius: var(--border-radius-md);
            box-shadow: var(--shadow-medium);
            display: none;
            z-index: 2100;
            animation: slideInFromRight 0.5s cubic-bezier(0.68, -0.55, 0.265, 1.55);
            max-width: 350px;
            border-left: 4px solid var(--success-hover);
        }
        
        .new-appointment-notification i {
            margin-right: 10px;
            font-size: 1.2rem;
            animation: bounce 1s infinite;
        }
        
        /* ============================================ */
        /* FOOTER */
        /* ============================================ */
        footer {
            background: linear-gradient(135deg, var(--primary-black) 0%, var(--secondary-black) 100%);
            color: var(--white);
            padding: 4rem 0 2.5rem;
            position: relative;
            overflow: hidden;
        }
        
        footer::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 4px;
            background: linear-gradient(90deg, var(--gold), var(--light-gold), var(--gold));
        }
        
        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 3rem;
            margin-bottom: 3rem;
        }
        
        .footer-column h3 {
            color: var(--gold);
            margin-bottom: 1.8rem;
            font-size: 1.4rem;
            position: relative;
            padding-bottom: 0.8rem;
        }
        
        .footer-column h3::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 50px;
            height: 2px;
            background: var(--gold);
        }
        
        .footer-column ul {
            list-style: none;
        }
        
        .footer-column li {
            margin-bottom: 1rem;
            display: flex;
            align-items: center;
            gap: 12px;
        }
        
        .footer-column i {
            color: var(--gold);
            width: 20px;
        }
        
        .footer-column a {
            color: var(--white);
            text-decoration: none;
            transition: all var(--transition-fast);
            opacity: 0.9;
        }
        
        .footer-column a:hover {
            color: var(--light-gold);
            opacity: 1;
            transform: translateX(5px);
        }
        
        .social-links {
            display: flex;
            gap: 1rem;
            margin-top: 2rem;
        }
        
        .social-links a {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 45px;
            height: 45px;
            border-radius: 50%;
            background: rgba(255, 255, 255, 0.1);
            color: var(--white);
            transition: all var(--transition-normal);
            border: 1px solid rgba(255, 255, 255, 0.2);
        }
        
        .social-links a:hover {
            background: var(--gold);
            color: var(--primary-black);
            transform: translateY(-5px) rotate(10deg);
            border-color: var(--gold);
        }
        
        .copyright {
            text-align: center;
            padding-top: 2.5rem;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            color: var(--dark-gray);
            font-size: 0.95rem;
        }
        
        /* ============================================ */
        /* ESTILOS PARA EL CLIENTE - MEJORADOS */
        /* ============================================ */
        .available-time-slot {
            background: linear-gradient(135deg, #e8f5e8 0%, #d4edda 100%) !important;
            color: #155724 !important;
            border-left: 4px solid var(--success) !important;
            font-weight: 600;
        }
        
        .available-time-slot:hover {
            background: linear-gradient(135deg, #d4edda 0%, #c3e6cb 100%) !important;
            transform: translateY(-2px);
        }
        
        .selected-date {
            background: rgba(212, 175, 55, 0.12) !important;
            font-weight: 700 !important;
            border: 2px solid var(--gold) !important;
        }
        
        .date-display {
            display: block;
            margin-top: 0.5rem;
            font-size: 0.95rem;
            color: var(--dark-gray);
            font-style: italic;
            padding: 0.8rem;
            background: var(--light-gray);
            border-radius: var(--border-radius-sm);
            border-left: 3px solid var(--gold);
        }
        
        /* Estado de día no laborable */
        .non-working-day {
            color: var(--dark-gray);
            opacity: 0.5;
            text-decoration: line-through;
        }
        
        .day-label.disabled-day {
            color: var(--dark-gray);
            opacity: 0.7;
        }
        
        .day-label.disabled-day input[type="checkbox"]:checked + span {
            text-decoration: line-through;
        }
        
        /* ============================================ */
        /* MODAL DE LOGIN */
        /* ============================================ */
        .login-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.85);
            backdrop-filter: blur(4px);
            z-index: 2000;
            align-items: center;
            justify-content: center;
            animation: fadeIn 0.3s ease;
        }
        
        .login-content {
            background: var(--white);
            border-radius: var(--border-radius-lg);
            width: 90%;
            max-width: 450px;
            padding: 3rem;
            position: relative;
            box-shadow: var(--shadow-heavy);
            animation: slideUp 0.4s ease;
            border: 1px solid var(--medium-gray);
        }
        
        /* ============================================ */
        /* CALENDARIO FLATPICKR - CORREGIDO PARA EXPORTACIÓN */
        /* ============================================ */
        .flatpickr-calendar {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif !important;
            border-radius: var(--border-radius-lg) !important;
            box-shadow: var(--shadow-heavy) !important;
            border: 1px solid var(--medium-gray) !important;
            width: 100% !important;
            max-width: 100% !important;
            overflow: hidden;
            position: absolute !important;
            z-index: 9999 !important;
        }
        
        /* CALENDARIO CENTRADO Y SIN MOVER LA PÁGINA */
        .flatpickr-calendar.open {
            position: fixed !important;
            top: 50% !important;
            left: 50% !important;
            transform: translate(-50%, -50%) !important;
            width: auto !important;
            min-width: 300px !important;
            max-width: 95vw !important;
            max-height: 80vh !important;
            overflow-y: auto !important;
            animation: fadeInScale 0.3s ease !important;
        }
        
        @keyframes fadeInScale {
            from {
                opacity: 0;
                transform: translate(-50%, -50%) scale(0.9);
            }
            to {
                opacity: 1;
                transform: translate(-50%, -50%) scale(1);
            }
        }
        
        .flatpickr-day.selected {
            background: linear-gradient(135deg, var(--gold) 0%, var(--dark-gold) 100%) !important;
            border-color: var(--gold) !important;
            color: var(--primary-black) !important;
            font-weight: 700 !important;
            box-shadow: 0 2px 8px rgba(212, 175, 55, 0.3) !important;
        }
        
        .flatpickr-day.today {
            border: 2px solid var(--gold) !important;
            background: rgba(212, 175, 55, 0.1) !important;
        }
        
        .flatpickr-day.today:hover {
            background: rgba(212, 175, 55, 0.2) !important;
            border-color: var(--gold) !important;
        }
        
        .flatpickr-day:hover {
            background: var(--light-gold) !important;
            border-color: var(--gold) !important;
        }
        
        /* DÍAS DE LA SEMANA - RESPONSIVE */
        .flatpickr-weekday {
            color: var(--primary-black) !important;
            font-weight: 700 !important;
            font-size: 14px !important;
            width: 14.28% !important;
            text-align: center !important;
            padding: 12px 0 !important;
            background: var(--light-gray) !important;
            text-transform: uppercase !important;
            letter-spacing: 0.5px !important;
        }
        
        /* Nombres completos para pantallas grandes */
        @media (min-width: 769px) {
            .flatpickr-weekday:nth-child(1)::after { content: "DOMINGO"; }
            .flatpickr-weekday:nth-child(2)::after { content: "LUNES"; }
            .flatpickr-weekday:nth-child(3)::after { content: "MARTES"; }
            .flatpickr-weekday:nth-child(4)::after { content: "MIÉRCOLES"; }
            .flatpickr-weekday:nth-child(5)::after { content: "JUEVES"; }
            .flatpickr-weekday:nth-child(6)::after { content: "VIERNES"; }
            .flatpickr-weekday:nth-child(7)::after { content: "SÁBADO"; }
        }
        
        /* Abreviaturas para tablets */
        @media (min-width: 481px) and (max-width: 768px) {
            .flatpickr-weekday:nth-child(1)::after { content: "DOM"; }
            .flatpickr-weekday:nth-child(2)::after { content: "LUN"; }
            .flatpickr-weekday:nth-child(3)::after { content: "MAR"; }
            .flatpickr-weekday:nth-child(4)::after { content: "MIÉ"; }
            .flatpickr-weekday:nth-child(5)::after { content: "JUE"; }
            .flatpickr-weekday:nth-child(6)::after { content: "VIE"; }
            .flatpickr-weekday:nth-child(7)::after { content: "SÁB"; }
            
            .flatpickr-weekday {
                font-size: 12px !important;
                padding: 10px 0 !important;
            }
        }
        
        /* Letras únicas para móviles muy pequeños */
        @media (max-width: 480px) {
            .flatpickr-weekday:nth-child(1)::after { content: "D"; }
            .flatpickr-weekday:nth-child(2)::after { content: "L"; }
            .flatpickr-weekday:nth-child(3)::after { content: "M"; }
            .flatpickr-weekday:nth-child(4)::after { content: "M"; }
            .flatpickr-weekday:nth-child(5)::after { content: "J"; }
            .flatpickr-weekday:nth-child(6)::after { content: "V"; }
            .flatpickr-weekday:nth-child(7)::after { content: "S"; }
            
            .flatpickr-weekday {
                font-size: 11px !important;
                padding: 8px 0 !important;
            }
            
            .flatpickr-calendar.open {
                max-height: 65vh !important;
                min-width: 95vw !important;
            }
            
            .flatpickr-day {
                height: 36px !important;
                line-height: 36px !important;
                margin: 2px !important;
            }
        }
        
        .flatpickr-weekday span {
            display: none !important;
        }
        
        .flatpickr-month {
            background: linear-gradient(135deg, var(--secondary-black) 0%, var(--primary-black) 100%) !important;
            color: white !important;
            padding: 15px 0 !important;
            border-radius: var(--border-radius-lg) var(--border-radius-lg) 0 0 !important;
        }
        
        .flatpickr-current-month .flatpickr-monthDropdown-months {
            color: white !important;
            font-weight: 700 !important;
            font-size: 18px !important;
            background: transparent !important;
            border: none !important;
            padding: 5px 10px !important;
        }
        
        .flatpickr-current-month input.cur-year {
            color: white !important;
            font-weight: 700 !important;
            font-size: 18px !important;
            background: transparent !important;
            border: none !important;
            padding: 5px 10px !important;
        }
        
        .flatpickr-prev-month, .flatpickr-next-month {
            color: white !important;
            padding: 10px 15px !important;
            transition: all var(--transition-fast) !important;
            border-radius: var(--border-radius-sm) !important;
        }
        
        .flatpickr-prev-month:hover, .flatpickr-next-month:hover {
            color: var(--light-gold) !important;
            background: rgba(255, 255, 255, 0.1) !important;
        }
        
        .flatpickr-day {
            border-radius: var(--border-radius-sm) !important;
            margin: 4px !important;
            height: 42px !important;
            line-height: 42px !important;
            font-weight: 500 !important;
            transition: all var(--transition-fast) !important;
        }
        
        /* Días deshabilitados */
        .flatpickr-day.disabled {
            color: #bbb !important;
            background: var(--light-gray) !important;
            cursor: not-allowed !important;
            text-decoration: line-through !important;
            opacity: 0.6 !important;
        }
        
        .flatpickr-day.disabled:hover {
            background: var(--light-gray) !important;
            color: #bbb !important;
        }
        
        /* ============================================ */
        /* ESTILOS PARA IMPRESIÓN/EXPORTACIÓN - CRÍTICOS */
        /* ============================================ */
        @media print {
            /* Ocultar todo excepto el comprobante */
            body * {
                visibility: hidden;
            }
            
            /* Mostrar solo el comprobante */
            .voucher-printable,
            .voucher-printable * {
                visibility: visible;
            }
            
            .voucher-printable {
                position: absolute !important;
                top: 0 !important;
                left: 0 !important;
                width: 100% !important;
                height: auto !important;
                margin: 0 !important;
                padding: 20px !important;
                box-shadow: none !important;
                border: none !important;
                background: white !important;
                font-size: 14px !important;
                line-height: 1.4 !important;
            }
            
            /* Ocultar elementos no necesarios */
            .no-print,
            .flatpickr-calendar,
            .modal,
            header,
            footer,
            nav,
            .btn,
            .close-modal {
                display: none !important;
            }
            
            /* Asegurar que las tablas no se corten */
            table, tr, td, th {
                page-break-inside: avoid !important;
            }
            
            /* Eliminar fondos y colores complejos */
            * {
                -webkit-print-color-adjust: exact !important;
                color-adjust: exact !important;
            }
            
            /* Configurar márgenes de página */
            @page {
                margin: 0.5cm;
                size: auto;
            }
        }
        
        /* Clase para elementos que no deben imprimirse */
        .no-print {
            @media print {
                display: none !important;
            }
        }
        
        /* ============================================ */
        /* ANIMACIONES */
        /* ============================================ */
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        
        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
        
        @keyframes slideUp {
            from {
                opacity: 0;
                transform: translateY(40px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
        
        @keyframes slideInRight {
            from {
                opacity: 0;
                transform: translateX(20px);
            }
            to {
                opacity: 1;
                transform: translateX(0);
            }
        }
        
        @keyframes slideInFromRight {
            from {
                opacity: 0;
                transform: translateX(100%);
            }
            to {
                opacity: 1;
                transform: translateX(0);
            }
        }
        
        @keyframes bounce {
            0%, 100% {
                transform: translateY(0);
            }
            50% {
                transform: translateY(-5px);
            }
        }
        
        /* Animación suave para el modal de detalles */
        @keyframes modalSlideIn {
            from {
                opacity: 0;
                transform: translateY(-30px) scale(0.95);
            }
            to {
                opacity: 1;
                transform: translateY(0) scale(1);
            }
        }
        
        .appointment-details-content {
            animation: modalSlideIn 0.3s ease-out;
        }
        
        /* ============================================ */
        /* RESPONSIVE GENERAL */
        /* ============================================ */
        @media (max-width: 992px) {
            .hero h2 {
                font-size: 2.8rem;
            }
            
            .section-title h2 {
                font-size: 2.4rem;
            }
            
            .admin-title {
                font-size: 2rem;
            }
            
            .calendar-controls {
                flex-direction: column;
                align-items: stretch;
                gap: 1rem;
            }
            
            .view-toggle {
                justify-content: center;
            }
        }
        
        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
                text-align: center;
                gap: 1.5rem;
            }
            
            nav ul {
                flex-wrap: wrap;
                justify-content: center;
                gap: 1rem;
            }
            
            .hero {
                padding: 4rem 0;
            }
            
            .hero h2 {
                font-size: 2.4rem;
            }
            
            .hero p {
                font-size: 1.1rem;
            }
            
            .services {
                padding: 4rem 0;
            }
            
            .form-row, .day-hours {
                grid-template-columns: 1fr;
                gap: 1rem;
            }
            
            .modal-content, .login-content {
                padding: 2rem;
                width: 95%;
            }
            
            .admin-header {
                flex-direction: column;
                align-items: stretch;
            }
            
            .admin-actions {
                justify-content: center;
            }
        }
        
        @media (max-width: 480px) {
            .hero h2 {
                font-size: 2rem;
            }
            
            .section-title h2 {
                font-size: 1.8rem;
            }
            
            .modal-title {
                font-size: 1.8rem;
            }
            
            .btn {
                padding: 0.9rem 1.8rem;
                font-size: 1rem;
            }
            
            .calendar-stats {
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
    <header class="no-print">
        <div class="container">
            <div class="header-content">
                <div class="logo">
                    <i class="fas fa-cut"></i>
                    <h1>Barber<span>Shop</span> Elite</h1>
                </div>
                <nav>
                    <ul>
                        <li><a href="#services" class="smooth-transition"><i class="fas fa-concierge-bell"></i> Servicios</a></li>
                        <li><a href="#" id="adminLoginBtn" class="smooth-transition"><i class="fas fa-user-shield"></i> Admin</a></li>
                    </ul>
                </nav>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero no-print">
        <div class="container">
            <div class="hero-content">
                <h2>Estilo y Precisión en Cada Corte</h2>
                <p>En BarberShop Elite combinamos tradición barbera con las últimas tendencias. Reservá tu turno y experimentá el mejor servicio de peluquería.</p>
                <a href="#" class="btn" id="reserveBtn">
                    <i class="fas fa-calendar-plus"></i> Reservar Turno
                </a>
            </div>
        </div>
    </section>

    <!-- Sección de Servicios -->
    <section class="services" id="services">
        <div class="container">
            <div class="section-title">
                <h2>Nuestros Servicios</h2>
                <p>Ofrecemos una amplia gama de servicios para cuidar tu imagen y realzar tu estilo personal.</p>
            </div>
            <div class="services-grid">
                <div class="service-card smooth-transition">
                    <div class="service-icon">
                        <i class="fas fa-cut"></i>
                    </div>
                    <h3>Corte de Cabello</h3>
                    <p>Corte profesional con las últimas tendencias y técnicas de barbería. Incluye lavado y peinado.</p>
                </div>
                <div class="service-card smooth-transition">
                    <div class="service-icon">
                        <i class="fas fa-palette"></i>
                    </div>
                    <h3>Tintura</h3>
                    <p>Coloración profesional con productos de alta calidad y duración. Asesoramiento personalizado.</p>
                </div>
                <div class="service-card smooth-transition">
                    <div class="service-icon">
                        <i class="fas fa-air-freshener"></i>
                    </div>
                    <h3>Tratamientos</h3>
                    <p>Tratamientos capilares para revitalizar y fortalecer tu cabello. Recuperá la vitalidad perdida.</p>
                </div>
                <div class="service-card smooth-transition">
                    <div class="service-icon">
                        <i class="fas fa-user"></i>
                    </div>
                    <h3>Arreglo de Barba</h3>
                    <p>Perfilado, recorte y cuidado completo de barba y bigote. Incluye tratamiento de hidratación.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Modal de Reserva -->
    <div class="modal no-print" id="reservationModal">
        <div class="modal-content">
            <span class="close-modal" id="closeReservationModal">&times;</span>
            <h2 class="modal-title">Reservar Turno</h2>
            
            <div class="alert alert-success" id="successAlert">
                <i class="fas fa-check-circle"></i> ¡Tu turno fue reservado con éxito! Te esperamos.
            </div>
            
            <div class="alert alert-error" id="errorAlert">
                <i class="fas fa-exclamation-circle"></i> Ha ocurrido un error. Por favor, intentá nuevamente.
            </div>
            
            <form id="reservationForm">
                <div class="form-group">
                    <label for="clientName" class="required">Nombre Completo</label>
                    <input type="text" id="clientName" class="form-control" required placeholder="Ej: Juan Pérez" maxlength="50">
                </div>
                <div class="form-group">
                    <label for="clientPhone" class="required">Teléfono</label>
                    <input type="tel" id="clientPhone" class="form-control" required placeholder="Ej: 11 1234-5678" pattern="[0-9\s\-\(\)\+]+" title="Ingresá un número de teléfono válido">
                </div>
                <div class="form-group">
                    <label for="serviceType" class="required">Servicio</label>
                    <div class="select-wrapper">
                        <select id="serviceType" class="form-control" required>
                            <option value="">Seleccioná un servicio</option>
                            <option value="Corte de Cabello">Corte de Cabello - 45 min</option>
                            <option value="Tintura">Tintura - 60 min</option>
                            <option value="Tratamiento Capilar">Tratamiento Capilar - 30 min</option>
                            <option value="Arreglo de Barba">Arreglo de Barba - 30 min</option>
                            <option value="Corte y Barba">Corte y Barba - 75 min</option>
                            <option value="Servicio Completo">Servicio Completo - 90 min</option>
                        </select>
                    </div>
                </div>
                <div class="form-group">
                    <label for="appointmentDate" class="required">Fecha</label>
                    <div class="date-picker-wrapper">
                        <input type="text" id="appointmentDate" class="form-control" required placeholder="Seleccioná una fecha" readonly>
                        <i class="fas fa-calendar-alt"></i>
                    </div>
                    <div class="date-display" id="selectedDateDisplay">Hoy: <span id="todayDisplay"></span></div>
                </div>
                <div class="form-group">
                    <label for="appointmentTime" class="required">Horario</label>
                    <div class="select-wrapper">
                        <select id="appointmentTime" class="form-control" required disabled>
                            <option value="">Seleccioná un horario disponible</option>
                        </select>
                    </div>
                    <div id="dateStatus" style="margin-top: 10px; font-size: 0.95rem; min-height: 24px;"></div>
                </div>
                <button type="submit" class="btn btn-block" id="submitBtn">
                    <i class="fas fa-check-circle"></i> Confirmar Reserva
                </button>
            </form>
        </div>
    </div>

    <!-- Panel de Administración -->
    <section class="admin-panel no-print" id="adminPanel">
        <div class="container">
            <div class="admin-header">
                <h2 class="admin-title">
                    <i class="fas fa-user-shield"></i> Panel de Administración
                </h2>
                <div class="admin-actions">
                    <button class="btn btn-secondary" id="refreshCalendar">
                        <i class="fas fa-sync-alt"></i> Actualizar
                    </button>
                    <button class="btn btn-info" id="businessHoursBtn">
                        <i class="fas fa-clock"></i> Horarios
                    </button>
                    <button class="btn btn-danger" id="logoutBtn">
                        <i class="fas fa-sign-out-alt"></i> Cerrar Sesión
                    </button>
                </div>
            </div>
            
            <!-- Sección de Horarios de Atención -->
            <div class="business-hours-section" id="businessHoursSection" style="display: none;">
                <div class="section-header">
                    <h3><i class="fas fa-clock"></i> Configurar Horarios de Atención</h3>
                    <button class="btn btn-success" id="saveBusinessHours">
                        <i class="fas fa-save"></i> Guardar Horarios
                    </button>
                </div>
                
                <div class="alert alert-success" id="businessHoursSuccessAlert" style="display: none;">
                    <i class="fas fa-check-circle"></i> ¡Horarios guardados correctamente!
                </div>
                
                <form id="businessHoursForm">
                    <div class="global-settings">
                        <h4 style="margin-bottom: 1.5rem; color: var(--primary-black);">
                            <i class="fas fa-cog"></i> Configuración General
                        </h4>
                        <div class="form-row">
                            <div class="time-input">
                                <label class="required">Duración del Turno (minutos)</label>
                                <input type="number" id="appointmentDuration" class="form-control" min="15" max="120" step="15" value="45" required>
                            </div>
                            <div class="time-input">
                                <label>Tiempo de Descanso (minutos)</label>
                                <input type="number" id="breakTime" class="form-control" min="0" max="30" step="5" value="15">
                            </div>
                        </div>
                    </div>
                    
                    <h4 style="margin-bottom: 1.5rem; color: var(--primary-black);">
                        <i class="fas fa-calendar-day"></i> Horarios por Día
                    </h4>
                    <div class="day-hours-container">
                        <!-- Días de la semana -->
                        <div class="day-hours">
                            <div class="day-label">
                                <input type="checkbox" id="mondayActive" checked>
                                <span>Lunes</span>
                            </div>
                            <div class="time-input">
                                <label>Hora de inicio</label>
                                <input type="time" id="mondayStart" class="form-control" value="09:00">
                            </div>
                            <div class="time-input">
                                <label>Hora de fin</label>
                                <input type="time" id="mondayEnd" class="form-control" value="20:00">
                            </div>
                        </div>
                        
                        <div class="day-hours">
                            <div class="day-label">
                                <input type="checkbox" id="tuesdayActive" checked>
                                <span>Martes</span>
                            </div>
                            <div class="time-input">
                                <label>Hora de inicio</label>
                                <input type="time" id="tuesdayStart" class="form-control" value="09:00">
                            </div>
                            <div class="time-input">
                                <label>Hora de fin</label>
                                <input type="time" id="tuesdayEnd" class="form-control" value="20:00">
                            </div>
                        </div>
                        
                        <div class="day-hours">
                            <div class="day-label">
                                <input type="checkbox" id="wednesdayActive" checked>
                                <span>Miércoles</span>
                            </div>
                            <div class="time-input">
                                <label>Hora de inicio</label>
                                <input type="time" id="wednesdayStart" class="form-control" value="09:00">
                            </div>
                            <div class="time-input">
                                <label>Hora de fin</label>
                                <input type="time" id="wednesdayEnd" class="form-control" value="20:00">
                            </div>
                        </div>
                        
                        <div class="day-hours">
                            <div class="day-label">
                                <input type="checkbox" id="thursdayActive" checked>
                                <span>Jueves</span>
                            </div>
                            <div class="time-input">
                                <label>Hora de inicio</label>
                                <input type="time" id="thursdayStart" class="form-control" value="09:00">
                            </div>
                            <div class="time-input">
                                <label>Hora de fin</label>
                                <input type="time" id="thursdayEnd" class="form-control" value="20:00">
                            </div>
                        </div>
                        
                        <div class="day-hours">
                            <div class="day-label">
                                <input type="checkbox" id="fridayActive" checked>
                                <span>Viernes</span>
                            </div>
                            <div class="time-input">
                                <label>Hora de inicio</label>
                                <input type="time" id="fridayStart" class="form-control" value="09:00">
                            </div>
                            <div class="time-input">
                                <label>Hora de fin</label>
                                <input type="time" id="fridayEnd" class="form-control" value="20:00">
                            </div>
                        </div>
                        
                        <div class="day-hours">
                            <div class="day-label">
                                <input type="checkbox" id="saturdayActive" checked>
                                <span>Sábado</span>
                            </div>
                            <div class="time-input">
                                <label>Hora de inicio</label>
                                <input type="time" id="saturdayStart" class="form-control" value="09:00">
                            </div>
                            <div class="time-input">
                                <label>Hora de fin</label>
                                <input type="time" id="saturdayEnd" class="form-control" value="18:00">
                            </div>
                        </div>
                        
                        <div class="day-hours">
                            <div class="day-label">
                                <input type="checkbox" id="sundayActive">
                                <span>Domingo</span>
                            </div>
                            <div class="time-input">
                                <label>Hora de inicio</label>
                                <input type="time" id="sundayStart" class="form-control" value="09:00" disabled>
                            </div>
                            <div class="time-input">
                                <label>Hora de fin</label>
                                <input type="time" id="sundayEnd" class="form-control" value="18:00" disabled>
                            </div>
                        </div>
                    </div>
                </form>
            </div>
            
            <!-- Calendario Profesional -->
            <div class="admin-calendar-section" id="calendarSection">
                <div class="calendar-controls">
                    <div style="display: flex; gap: 0.5rem;">
                        <button class="btn btn-small btn-secondary" id="prevBtn">
                            <i class="fas fa-chevron-left"></i> Anterior
                        </button>
                        <button class="btn btn-small" id="todayBtn">Hoy</button>
                        <button class="btn btn-small btn-secondary" id="nextBtn">
                            Siguiente <i class="fas fa-chevron-right"></i>
                        </button>
                    </div>
                    <div class="view-toggle">
                        <button class="view-btn active" data-view="timeGridWeek">Semana</button>
                        <button class="view-btn" data-view="timeGridDay">Día</button>
                        <button class="view-btn" data-view="dayGridMonth">Mes</button>
                    </div>
                    <div id="calendarTitle" style="font-weight: 700; color: var(--primary-black); font-size: 1.1rem;"></div>
                </div>
                
                <div id="calendar"></div>
                
                <!-- Estadísticas -->
                <div class="calendar-stats">
                    <div class="stat-card">
                        <h4><i class="fas fa-clock"></i> Hoy</h4>
                        <p id="todayCount">0 turnos</p>
                    </div>
                    <div class="stat-card">
                        <h4><i class="fas fa-calendar-week"></i> Esta Semana</h4>
                        <p id="weekCount">0 turnos</p>
                    </div>
                    <div class="stat-card">
                        <h4><i class="fas fa-user-clock"></i> Pendientes</h4>
                        <p id="pendingCount">0 turnos</p>
                    </div>
                    <div class="stat-card">
                        <h4><i class="fas fa-check-circle"></i> Confirmados</h4>
                        <p id="confirmedCount">0 turnos</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Modal de detalles del turno - Corregido -->
    <div class="appointment-details-modal no-print" id="appointmentDetailsModal">
        <div class="appointment-details-content">
            <span class="close-modal" id="closeDetailsModal">&times;</span>
            <h2 class="details-title">Detalles del Turno</h2>
            
            <!-- Contenedor para información dinámica -->
            <div id="detailsInfo"></div>
            
            <!-- Contenedor para botones de acción -->
            <div id="detailsActions"></div>
        </div>
    </div>

    <!-- Modal de Login -->
    <div class="login-modal no-print" id="loginModal">
        <div class="login-content">
            <span class="close-modal" id="closeLoginModal">&times;</span>
            <h2 class="modal-title">Acceso Administrador</h2>
            
            <div class="alert alert-error" id="loginErrorAlert">
                <i class="fas fa-exclamation-circle"></i> Contraseña incorrecta. Intentá nuevamente.
            </div>
            
            <form id="loginForm">
                <div class="form-group">
                    <label for="adminPassword" class="required">Contraseña</label>
                    <input type="password" id="adminPassword" class="form-control" required placeholder="Ingresá la contraseña">
                </div>
                <button type="submit" class="btn btn-block">
                    <i class="fas fa-sign-in-alt"></i> Ingresar
                </button>
            </form>
        </div>
    </div>

    <!-- Notificación de nuevo turno -->
    <div class="new-appointment-notification no-print" id="newAppointmentNotification">
        <i class="fas fa-bell"></i> ¡Nuevo turno reservado!
    </div>

    <!-- Footer -->
    <footer class="no-print">
        <div class="container">
            <div class="footer-content">
                <div class="footer-column">
                    <h3>BarberShop Elite</h3>
                    <p style="margin-bottom: 1.5rem; opacity: 0.9;">Tu peluquería de confianza con años de experiencia en cortes clásicos y modernos.</p>
                    <div class="social-links">
                        <a href="#" title="Facebook"><i class="fab fa-facebook-f"></i></a>
                        <a href="#" title="Instagram"><i class="fab fa-instagram"></i></a>
                        <a href="#" title="Twitter"><i class="fab fa-twitter"></i></a>
                        <a href="#" title="WhatsApp"><i class="fab fa-whatsapp"></i></a>
                    </div>
                </div>
                <div class="footer-column">
                    <h3>Horarios</h3>
                    <ul>
                        <li><i class="far fa-clock"></i> Lunes a Viernes: 9:00 - 20:00</li>
                        <li><i class="far fa-clock"></i> Sábados: 9:00 - 18:00</li>
                        <li><i class="far fa-clock"></i> Domingos: Cerrado</li>
                    </ul>
                </div>
                <div class="footer-column">
                    <h3>Contacto</h3>
                    <ul>
                        <li><i class="fas fa-map-marker-alt"></i> Calle Principal 123, CABA</li>
                        <li><i class="fas fa-phone"></i> (011) 1234-5678</li>
                        <li><i class="fas fa-envelope"></i> info@barbershopelite.com</li>
                        <li><i class="fas fa-globe"></i> www.barbershopelite.com</li>
                    </ul>
                </div>
            </div>
            <div class="copyright">
                <p>&copy; 2023 BarberShop Elite. Todos los derechos reservados.</p>
                <p style="margin-top: 0.5rem; font-size: 0.9rem; opacity: 0.8;">Sistema desarrollado para uso comercial profesional</p>
            </div>
        </div>
    </footer>

    <!-- Scripts -->
    <!-- Firebase 9.x compatibilidad web -->
    <script src="https://www.gstatic.com/firebasejs/9.22.2/firebase-app-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.22.2/firebase-firestore-compat.js"></script>
    <!-- FullCalendar JS -->
    <script src='https://cdn.jsdelivr.net/npm/fullcalendar@5.11.3/main.min.js'></script>
    <script src='https://cdn.jsdelivr.net/npm/fullcalendar@5.11.3/locales/es.min.js'></script>
    <!-- Flatpickr para selector de fecha en español -->
    <script src="https://cdn.jsdelivr.net/npm/flatpickr"></script>
    <script src="https://cdn.jsdelivr.net/npm/flatpickr/dist/l10n/es.js"></script>
    
    <script>
        // ============================================
        // SISTEMA BARBERSHOP ELITE CON FIREBASE
        // ============================================

        // Configuración de Firebase
        const firebaseConfig = {
            apiKey: "AIzaSyCV0nvFecXn1XhiKEgG-Qi2l6Zpe0szmTs",
            authDomain: "barberia1-a15c3.firebaseapp.com",
            projectId: "barberia1-a15c3",
            storageBucket: "barberia1-a15c3.firebasestorage.app",
            messagingSenderId: "70432185360",
            appId: "1:70432185360:web:bca85055187b3d3d3ffe95",
            measurementId: "G-CZR6XRFC99"
        };

        // Inicializar Firebase
        firebase.initializeApp(firebaseConfig);
        const db = firebase.firestore();

        // Configuración del sistema
        const CONFIG = {
            APP_NAME: 'BarberShop Elite',
            VERSION: '3.0.0',
            DEFAULT_APPOINTMENT_DURATION: 45,
            DEFAULT_BREAK_TIME: 15,
            MAX_FUTURE_DAYS: 90,
            ADMIN_PASSWORD: "admin123"
        };

        // Estado global de la aplicación
        const AppState = {
            appointments: [],
            businessHours: null,
            settings: {},
            isAdmin: false,
            flatpickrInstance: null,
            calendar: null,
            currentView: 'calendar',
            appointmentsListener: null
        };

        // Cache de elementos DOM
        const DOM = {
            reservationModal: document.getElementById('reservationModal'),
            loginModal: document.getElementById('loginModal'),
            appointmentDetailsModal: document.getElementById('appointmentDetailsModal'),
            reservationForm: document.getElementById('reservationForm'),
            loginForm: document.getElementById('loginForm'),
            businessHoursForm: document.getElementById('businessHoursForm'),
            appointmentDate: document.getElementById('appointmentDate'),
            appointmentTime: document.getElementById('appointmentTime'),
            adminPassword: document.getElementById('adminPassword'),
            reserveBtn: document.getElementById('reserveBtn'),
            submitBtn: document.getElementById('submitBtn'),
            refreshCalendar: document.getElementById('refreshCalendar'),
            businessHoursBtn: document.getElementById('businessHoursBtn'),
            logoutBtn: document.getElementById('logoutBtn'),
            saveBusinessHours: document.getElementById('saveBusinessHours'),
            prevBtn: document.getElementById('prevBtn'),
            todayBtn: document.getElementById('todayBtn'),
            nextBtn: document.getElementById('nextBtn'),
            adminPanel: document.getElementById('adminPanel'),
            businessHoursSection: document.getElementById('businessHoursSection'),
            calendarSection: document.getElementById('calendarSection'),
            dateStatus: document.getElementById('dateStatus'),
            selectedDateDisplay: document.getElementById('selectedDateDisplay'),
            todayDisplay: document.getElementById('todayDisplay'),
            calendarTitle: document.getElementById('calendarTitle'),
            detailsInfo: document.getElementById('detailsInfo'),
            detailsActions: document.getElementById('detailsActions'),
            todayCount: document.getElementById('todayCount'),
            weekCount: document.getElementById('weekCount'),
            pendingCount: document.getElementById('pendingCount'),
            confirmedCount: document.getElementById('confirmedCount'),
            successAlert: document.getElementById('successAlert'),
            errorAlert: document.getElementById('errorAlert'),
            loginErrorAlert: document.getElementById('loginErrorAlert'),
            businessHoursSuccessAlert: document.getElementById('businessHoursSuccessAlert'),
            newAppointmentNotification: document.getElementById('newAppointmentNotification')
        };

        // ============================================
        // FUNCIONES DE INICIALIZACIÓN
        // ============================================
        async function initApp() {
            await loadBusinessHours();
            setupEventListeners();
            initFlatpickr();
            updateTodayDisplay();
            improveReservationModalUX();
            
            console.log(`${CONFIG.APP_NAME} v${CONFIG.VERSION} - Sistema conectado a Firebase`);
        }

        async function loadBusinessHours() {
            try {
                const doc = await db.collection('settings').doc('businessHours').get();
                if (doc.exists) {
                    AppState.businessHours = doc.data();
                } else {
                    AppState.businessHours = getDefaultBusinessHours();
                    await db.collection('settings').doc('businessHours').set(AppState.businessHours);
                }
                
                loadBusinessHoursConfig();
            } catch (error) {
                console.error('Error al cargar horarios:', error);
                AppState.businessHours = getDefaultBusinessHours();
                loadBusinessHoursConfig();
            }
        }

        async function saveBusinessHoursToFirebase() {
            try {
                await db.collection('settings').doc('businessHours').set(AppState.businessHours);
                return true;
            } catch (error) {
                console.error('Error al guardar horarios:', error);
                return false;
            }
        }

        // ============================================
        // EVENT LISTENERS
        // ============================================
        function setupEventListeners() {
            DOM.reserveBtn.addEventListener('click', (e) => {
                e.preventDefault();
                openReservationModal();
            });
            
            document.getElementById('adminLoginBtn').addEventListener('click', (e) => {
                e.preventDefault();
                openLoginModal();
            });
            
            document.getElementById('closeReservationModal').addEventListener('click', closeReservationModal);
            document.getElementById('closeLoginModal').addEventListener('click', closeLoginModal);
            document.getElementById('closeDetailsModal').addEventListener('click', closeAppointmentDetailsModal);
            
            DOM.reservationForm.addEventListener('submit', handleReservationSubmit);
            DOM.loginForm.addEventListener('submit', handleLoginSubmit);
            
            DOM.refreshCalendar.addEventListener('click', refreshCalendar);
            DOM.businessHoursBtn.addEventListener('click', toggleBusinessHoursView);
            DOM.logoutBtn.addEventListener('click', logoutAdmin);
            DOM.saveBusinessHours.addEventListener('click', saveBusinessHoursConfig);
            
            DOM.prevBtn.addEventListener('click', () => AppState.calendar?.prev());
            DOM.todayBtn.addEventListener('click', () => {
                if (AppState.calendar) {
                    AppState.calendar.today();
                    AppState.calendar.changeView('timeGridWeek');
                }
            });
            DOM.nextBtn.addEventListener('click', () => AppState.calendar?.next());
            
            document.querySelectorAll('.view-btn').forEach(btn => {
                btn.addEventListener('click', function() {
                    document.querySelectorAll('.view-btn').forEach(b => b.classList.remove('active'));
                    this.classList.add('active');
                    if (AppState.calendar) {
                        AppState.calendar.changeView(this.dataset.view);
                    }
                });
            });
            
            document.querySelectorAll('.day-label input[type="checkbox"]').forEach(checkbox => {
                checkbox.addEventListener('change', function() {
                    const day = this.id.replace('Active', '').toLowerCase();
                    const startInput = document.getElementById(day + 'Start');
                    const endInput = document.getElementById(day + 'End');
                    
                    if (startInput && endInput) {
                        const isDisabled = !this.checked;
                        startInput.disabled = isDisabled;
                        endInput.disabled = isDisabled;
                        
                        const dayLabel = this.parentElement;
                        if (isDisabled) {
                            dayLabel.classList.add('disabled-day');
                        } else {
                            dayLabel.classList.remove('disabled-day');
                        }
                    }
                });
            });
            
            window.addEventListener('click', (e) => {
                if (e.target === DOM.reservationModal) closeReservationModal();
                if (e.target === DOM.loginModal) closeLoginModal();
                if (e.target === DOM.appointmentDetailsModal) closeAppointmentDetailsModal();
            });
            
            document.addEventListener('keydown', (e) => {
                if (e.key === 'Escape') {
                    if (DOM.reservationModal.style.display === 'flex') closeReservationModal();
                    if (DOM.loginModal.style.display === 'flex') closeLoginModal();
                    if (DOM.appointmentDetailsModal.style.display === 'flex') closeAppointmentDetailsModal();
                }
            });
        }

        function improveReservationModalUX() {
            DOM.appointmentTime.addEventListener('change', function() {
                setTimeout(() => {
                    const submitBtn = document.getElementById('submitBtn');
                    if (submitBtn) {
                        submitBtn.scrollIntoView({ 
                            behavior: 'smooth', 
                            block: 'center' 
                        });
                    }
                }, 300);
            });
        }

        // ============================================
        // FLATPICKR MEJORADO - CORREGIDO
        // ============================================
        function initFlatpickr() {
            const today = new Date();
            const maxDate = new Date();
            maxDate.setDate(today.getDate() + CONFIG.MAX_FUTURE_DAYS);
            
            if (AppState.flatpickrInstance) {
                AppState.flatpickrInstance.destroy();
            }
            
            AppState.flatpickrInstance = flatpickr("#appointmentDate", {
                locale: "es",
                dateFormat: "d/m/Y",
                defaultDate: today,
                minDate: today,
                maxDate: maxDate,
                onChange: function(selectedDates, dateStr) {
                    handleDateChange(selectedDates, dateStr);
                },
                onDayCreate: function(dObj, dStr, fp, dayElem) {
                    const date = dayElem.dateObj;
                    const dayIndex = date.getDay();
                    const dayName = getDayNameByIndex(dayIndex);
                    
                    if (AppState.businessHours && AppState.businessHours[dayName]) {
                        const dayConfig = AppState.businessHours[dayName];
                        if (!dayConfig.active) {
                            dayElem.classList.add('flatpickr-disabled');
                            dayElem.classList.add('disabled');
                        }
                    }
                }
            });
            
            const initialDate = AppState.flatpickrInstance.selectedDates[0];
            if (initialDate) {
                handleDateChange([initialDate], AppState.flatpickrInstance.input.value);
            }
            
            updateTodayDisplay();
        }

        async function handleDateChange(selectedDates, dateStr) {
            if (selectedDates.length > 0) {
                const dateObj = selectedDates[0];
                const formattedDate = formatDateForStorage(dateObj);
                
                updateSelectedDateDisplay(dateObj);
                await generateTimeSlots(formattedDate);
            }
        }

        function updateTodayDisplay() {
            const today = new Date();
            const options = { weekday: 'long', day: 'numeric', month: 'long', year: 'numeric' };
            DOM.todayDisplay.textContent = today.toLocaleDateString('es-ES', options);
        }

        function updateSelectedDateDisplay(date) {
            const options = { weekday: 'long', day: 'numeric', month: 'long', year: 'numeric' };
            const formattedDate = date.toLocaleDateString('es-ES', options);
            DOM.selectedDateDisplay.innerHTML = `Fecha seleccionada: <strong>${formattedDate}</strong>`;
        }

        // ============================================
        // MANEJO DE HORARIOS COMERCIALES
        // ============================================
        function getDefaultBusinessHours() {
            return {
                sunday: { active: false, start: '09:00', end: '18:00' },
                monday: { active: true, start: '09:00', end: '20:00' },
                tuesday: { active: true, start: '09:00', end: '20:00' },
                wednesday: { active: true, start: '09:00', end: '20:00' },
                thursday: { active: true, start: '09:00', end: '20:00' },
                friday: { active: true, start: '09:00', end: '20:00' },
                saturday: { active: true, start: '09:00', end: '18:00' },
                appointmentDuration: CONFIG.DEFAULT_APPOINTMENT_DURATION,
                breakTime: CONFIG.DEFAULT_BREAK_TIME
            };
        }

        function loadBusinessHoursConfig() {
            if (!AppState.businessHours) return;
            
            const config = AppState.businessHours;
            
            document.getElementById('appointmentDuration').value = config.appointmentDuration || CONFIG.DEFAULT_APPOINTMENT_DURATION;
            document.getElementById('breakTime').value = config.breakTime || CONFIG.DEFAULT_BREAK_TIME;
            
            const days = ['sunday', 'monday', 'tuesday', 'wednesday', 'thursday', 'friday', 'saturday'];
            
            days.forEach(day => {
                const dayConfig = config[day];
                if (dayConfig) {
                    const checkbox = document.getElementById(day + 'Active');
                    const startInput = document.getElementById(day + 'Start');
                    const endInput = document.getElementById(day + 'End');
                    const dayLabel = document.querySelector(`#${day}Active`).parentElement;
                    
                    if (checkbox && startInput && endInput) {
                        checkbox.checked = dayConfig.active;
                        startInput.value = dayConfig.start;
                        endInput.value = dayConfig.end;
                        startInput.disabled = !dayConfig.active;
                        endInput.disabled = !dayConfig.active;
                        
                        if (!dayConfig.active) {
                            dayLabel.classList.add('disabled-day');
                        } else {
                            dayLabel.classList.remove('disabled-day');
                        }
                    }
                }
            });
        }

        async function saveBusinessHoursConfig() {
            const config = {};
            
            const appointmentDuration = parseInt(document.getElementById('appointmentDuration').value);
            const breakTime = parseInt(document.getElementById('breakTime').value);
            
            if (appointmentDuration < 15 || appointmentDuration > 120) {
                showNotification('La duración del turno debe estar entre 15 y 120 minutos', 'error');
                return;
            }
            
            if (breakTime < 0 || breakTime > 60) {
                showNotification('El tiempo de descanso debe estar entre 0 y 60 minutos', 'error');
                return;
            }
            
            config.appointmentDuration = appointmentDuration;
            config.breakTime = breakTime;
            
            const days = ['sunday', 'monday', 'tuesday', 'wednesday', 'thursday', 'friday', 'saturday'];
            let hasError = false;
            
            days.forEach(day => {
                const active = document.getElementById(day + 'Active').checked;
                const start = document.getElementById(day + 'Start').value;
                const end = document.getElementById(day + 'End').value;
                
                if (active && start >= end) {
                    showNotification(`Error en ${getDayDisplayName(day)}: La hora de inicio debe ser anterior a la hora de fin`, 'error');
                    hasError = true;
                    return;
                }
                
                config[day] = { active, start, end };
            });
            
            if (hasError) return;
            
            AppState.businessHours = config;
            
            const saved = await saveBusinessHoursToFirebase();
            
            if (saved) {
                DOM.businessHoursSuccessAlert.style.display = 'block';
                setTimeout(() => {
                    DOM.businessHoursSuccessAlert.style.display = 'none';
                }, 3000);
                
                AppState.flatpickrInstance.destroy();
                initFlatpickr();
                
                if (AppState.calendar) {
                    refreshCalendar();
                }
                
                showNotification('Horarios guardados correctamente', 'success');
            } else {
                showNotification('Error al guardar horarios', 'error');
            }
        }

        // ============================================
        // GENERACIÓN DE HORARIOS DISPONIBLES - CORREGIDO
        // ============================================
        async function generateTimeSlots(date) {
            if (!date || !AppState.businessHours) {
                DOM.appointmentTime.innerHTML = '<option value="">Seleccioná un horario disponible</option>';
                DOM.appointmentTime.disabled = true;
                return;
            }
            
            const dateObj = new Date(date);
            const dayIndex = dateObj.getDay();
            const dayName = getDayNameByIndex(dayIndex);
            const dayConfig = AppState.businessHours[dayName];
            
            DOM.appointmentTime.innerHTML = '<option value="">Seleccioná un horario disponible</option>';
            DOM.dateStatus.innerHTML = '';
            DOM.submitBtn.disabled = true;
            
            if (!dayConfig || !dayConfig.active) {
                DOM.appointmentTime.disabled = true;
                DOM.dateStatus.innerHTML = `
                    <span style="color: var(--danger); display: flex; align-items: center; gap: 8px;">
                        <i class="fas fa-times-circle"></i> No hay atención este día
                    </span>
                `;
                return;
            }
            
            DOM.appointmentTime.disabled = false;
            
            const formattedDate = formatDateForDisplay(date);
            DOM.dateStatus.innerHTML = `
                <span style="color: var(--success); display: flex; align-items: center; gap: 8px;">
                    <i class="fas fa-check-circle"></i> ${formattedDate} - Horario: ${dayConfig.start} - ${dayConfig.end}
                </span>
            `;
            
            const reservedAppointments = await getAppointmentsForDate(date);
            
            const appointmentDuration = AppState.businessHours.appointmentDuration || CONFIG.DEFAULT_APPOINTMENT_DURATION;
            const breakTime = AppState.businessHours.breakTime || CONFIG.DEFAULT_BREAK_TIME;
            const startTime = parseTimeString(dayConfig.start);
            const endTime = parseTimeString(dayConfig.end);
            
            const availableTimes = [];
            let currentTime = new Date(startTime);
            
            while (currentTime < endTime) {
                const timeString = formatTime24(currentTime);
                const endSlotTime = new Date(currentTime.getTime() + appointmentDuration * 60000);
                
                if (endSlotTime <= endTime) {
                    const hasConflict = reservedAppointments.some(apt => {
                        const aptStart = parseTimeString(apt.time);
                        const aptEnd = new Date(aptStart.getTime() + (apt.duration || appointmentDuration) * 60000);
                        
                        return (
                            (currentTime >= aptStart && currentTime < aptEnd) ||
                            (endSlotTime > aptStart && endSlotTime <= aptEnd) ||
                            (currentTime <= aptStart && endSlotTime >= aptEnd)
                        );
                    });
                    
                    if (!hasConflict) {
                        availableTimes.push({
                            time: timeString,
                            display: `${timeString} (${appointmentDuration} min)`
                        });
                    }
                }
                
                currentTime.setMinutes(currentTime.getMinutes() + appointmentDuration + breakTime);
            }
            
            updateTimeSelect(availableTimes);
        }

        async function getAppointmentsForDate(date) {
            try {
                const snapshot = await db.collection('appointments')
                    .where('date', '==', date)
                    .where('status', 'in', ['pending', 'confirmed'])
                    .get();
                
                return snapshot.docs.map(doc => doc.data());
            } catch (error) {
                console.error('Error al obtener turnos:', error);
                return [];
            }
        }

        function updateTimeSelect(availableTimes) {
            DOM.appointmentTime.innerHTML = '<option value="">Seleccioná un horario disponible</option>';
            
            if (availableTimes.length === 0) {
                const option = document.createElement('option');
                option.value = '';
                option.textContent = 'No hay horarios disponibles para esta fecha';
                option.disabled = true;
                DOM.appointmentTime.appendChild(option);
                DOM.appointmentTime.disabled = true;
                DOM.dateStatus.innerHTML += `
                    <div style="margin-top: 10px; color: var(--warning);">
                        <i class="fas fa-exclamation-triangle"></i> Todos los horarios están ocupados para esta fecha
                    </div>
                `;
                DOM.submitBtn.disabled = true;
                return;
            }
            
            const morningSlots = [];
            const afternoonSlots = [];
            
            availableTimes.forEach(timeSlot => {
                const hour = parseInt(timeSlot.time.split(':')[0]);
                if (hour < 12) {
                    morningSlots.push(timeSlot);
                } else {
                    afternoonSlots.push(timeSlot);
                }
            });
            
            if (morningSlots.length > 0) {
                const optgroup = document.createElement('optgroup');
                optgroup.label = 'Horarios de la mañana';
                morningSlots.forEach(slot => {
                    const option = document.createElement('option');
                    option.value = slot.time;
                    option.textContent = slot.display;
                    option.className = 'available-time-slot';
                    optgroup.appendChild(option);
                });
                DOM.appointmentTime.appendChild(optgroup);
            }
            
            if (afternoonSlots.length > 0) {
                const optgroup = document.createElement('optgroup');
                optgroup.label = 'Horarios de la tarde';
                afternoonSlots.forEach(slot => {
                    const option = document.createElement('option');
                    option.value = slot.time;
                    option.textContent = slot.display;
                    option.className = 'available-time-slot';
                    optgroup.appendChild(option);
                });
                DOM.appointmentTime.appendChild(optgroup);
            }
            
            DOM.appointmentTime.addEventListener('change', () => {
                DOM.submitBtn.disabled = !DOM.appointmentTime.value;
            });
            
            if (DOM.appointmentTime.value) {
                DOM.submitBtn.disabled = false;
            }
        }

        // ============================================
        // MANEJO DE RESERVAS CON FIREBASE
        // ============================================
        async function handleReservationSubmit(e) {
            e.preventDefault();
            
            const selectedDate = DOM.appointmentDate.value;
            if (!selectedDate) {
                showAlert('Por favor, seleccioná una fecha válida', 'error');
                return;
            }
            
            const dateParts = selectedDate.split('/');
            const formattedDate = `${dateParts[2]}-${dateParts[1].padStart(2, '0')}-${dateParts[0].padStart(2, '0')}`;
            
            const appointmentData = {
                id: generateId(),
                name: document.getElementById('clientName').value.trim(),
                phone: document.getElementById('clientPhone').value.trim(),
                service: document.getElementById('serviceType').value,
                date: formattedDate,
                time: DOM.appointmentTime.value,
                duration: AppState.businessHours.appointmentDuration || CONFIG.DEFAULT_APPOINTMENT_DURATION,
                status: 'pending',
                createdAt: new Date().toISOString(),
                updatedAt: new Date().toISOString(),
                notes: ''
            };
            
            if (!appointmentData.name || !appointmentData.phone || !appointmentData.service || !appointmentData.time) {
                showAlert('Por favor, completá todos los campos requeridos', 'error');
                return;
            }
            
            if (!/^[\d\s\+\-\(\)]{8,20}$/.test(appointmentData.phone.replace(/\s/g, ''))) {
                showAlert('Por favor, ingresá un número de teléfono válido', 'error');
                return;
            }
            
            try {
                const reservedAppointments = await getAppointmentsForDate(appointmentData.date);
                const hasConflict = reservedAppointments.some(apt => {
                    const aptStart = parseTimeString(apt.time);
                    const aptEnd = new Date(aptStart.getTime() + (apt.duration || appointmentData.duration) * 60000);
                    const selectedStart = parseTimeString(appointmentData.time);
                    const selectedEnd = new Date(selectedStart.getTime() + appointmentData.duration * 60000);
                    
                    return (
                        (selectedStart >= aptStart && selectedStart < aptEnd) ||
                        (selectedEnd > aptStart && selectedEnd <= aptEnd) ||
                        (selectedStart <= aptStart && selectedEnd >= aptEnd)
                    );
                });
                
                if (hasConflict) {
                    showAlert('Este horario ya fue reservado. Por favor, seleccioná otro horario.', 'error');
                    await generateTimeSlots(appointmentData.date);
                    return;
                }
                
                await db.collection('appointments').doc(appointmentData.id).set(appointmentData);
                
                showAlert('¡Turno reservado con éxito!', 'success');
                
                if (AppState.isAdmin) {
                    updateStats();
                }
                
                if (AppState.isAdmin) {
                    showNewAppointmentNotification();
                }
                
                setTimeout(() => {
                    closeReservationModal();
                    DOM.reservationForm.reset();
                }, 2000);
                
            } catch (error) {
                console.error('Error al guardar el turno:', error);
                showAlert('Error al reservar el turno. Por favor, intentá nuevamente.', 'error');
            }
        }

        // ============================================
        // CALENDARIO DE ADMINISTRACIÓN CON FIREBASE
        // ============================================
        function initCalendar() {
            const calendarEl = document.getElementById('calendar');
            
            AppState.calendar = new FullCalendar.Calendar(calendarEl, {
                locale: 'es',
                initialView: 'timeGridWeek',
                headerToolbar: false,
                allDaySlot: false,
                slotMinTime: '08:00:00',
                slotMaxTime: '21:00:00',
                slotDuration: '00:30:00',
                slotLabelInterval: '01:00:00',
                firstDay: 1,
                height: 'auto',
                expandRows: true,
                nowIndicator: true,
                businessHours: getBusinessHoursForCalendar(),
                slotLabelFormat: {
                    hour: '2-digit',
                    minute: '2-digit',
                    hour12: false
                },
                eventTimeFormat: {
                    hour: '2-digit',
                    minute: '2-digit',
                    hour12: false
                },
                events: getAppointmentsAsEvents(),
                eventDidMount: function(info) {
                    info.el.classList.add(info.event.extendedProps.status);
                    info.el.title = `${info.event.title}\nTel: ${info.event.extendedProps.phone}\nServicio: ${info.event.extendedProps.service}`;
                },
                eventClick: function(info) {
                    const appointment = AppState.appointments.find(apt => apt.id === info.event.id);
                    if (appointment) {
                        openAppointmentDetailsModal(appointment);
                    }
                },
                datesSet: function(info) {
                    updateCalendarTitle(info.start, info.end, info.view.type);
                    updateStats();
                }
            });
            
            AppState.calendar.render();
            updateCalendarTitle();
            
            setupAppointmentsListener();
        }

        function setupAppointmentsListener() {
            if (AppState.appointmentsListener) {
                AppState.appointmentsListener();
            }
            
            AppState.appointmentsListener = db.collection('appointments')
                .orderBy('createdAt', 'desc')
                .onSnapshot(snapshot => {
                    AppState.appointments = [];
                    snapshot.forEach(doc => {
                        AppState.appointments.push({ id: doc.id, ...doc.data() });
                    });
                    
                    if (AppState.calendar) {
                        AppState.calendar.removeAllEvents();
                        AppState.calendar.addEventSource(getAppointmentsAsEvents());
                    }
                    
                    updateStats();
                    
                    snapshot.docChanges().forEach(change => {
                        if (change.type === "added" && change.doc.data().status === 'pending') {
                            showNewAppointmentNotification();
                        }
                    });
                }, error => {
                    console.error('Error en listener de citas:', error);
                });
        }

        function refreshCalendar() {
            if (AppState.calendar) {
                AppState.calendar.setOption('businessHours', getBusinessHoursForCalendar());
                AppState.calendar.refetchEvents();
                updateStats();
                showNotification('Calendario actualizado', 'success');
            }
        }

        function getBusinessHoursForCalendar() {
            if (!AppState.businessHours) return [];
            
            const businessHours = [];
            const daysMap = {
                'sunday': 0, 'monday': 1, 'tuesday': 2, 'wednesday': 3,
                'thursday': 4, 'friday': 5, 'saturday': 6
            };
            
            Object.entries(AppState.businessHours).forEach(([day, config]) => {
                if (day !== 'appointmentDuration' && day !== 'breakTime' && config.active) {
                    businessHours.push({
                        daysOfWeek: [daysMap[day]],
                        startTime: config.start,
                        endTime: config.end
                    });
                }
            });
            
            return businessHours;
        }

        function getAppointmentsAsEvents() {
            return AppState.appointments.map(apt => {
                const startDateTime = `${apt.date}T${apt.time}:00`;
                const endDateTime = new Date(new Date(startDateTime).getTime() + apt.duration * 60000).toISOString();
                
                return {
                    id: apt.id,
                    title: `${apt.name} - ${apt.service}`,
                    start: startDateTime,
                    end: endDateTime,
                    extendedProps: {
                        name: apt.name,
                        phone: apt.phone,
                        service: apt.service,
                        status: apt.status,
                        duration: apt.duration
                    },
                    className: apt.status
                };
            });
        }

        // ============================================
        // FUNCIONES DE UTILIDAD
        // ============================================
        function formatDateForStorage(date) {
            const year = date.getFullYear();
            const month = String(date.getMonth() + 1).padStart(2, '0');
            const day = String(date.getDate()).padStart(2, '0');
            return `${year}-${month}-${day}`;
        }

        function formatDateForDisplay(dateString) {
            try {
                const date = new Date(dateString);
                const options = { weekday: 'long', day: 'numeric', month: 'long', year: 'numeric' };
                return date.toLocaleDateString('es-ES', options);
            } catch (e) {
                return dateString;
            }
        }

        function formatTime24(date) {
            return date.getHours().toString().padStart(2, '0') + ':' + 
                   date.getMinutes().toString().padStart(2, '0');
        }

        function parseTimeString(timeString) {
            const [hours, minutes] = timeString.split(':').map(Number);
            const date = new Date();
            date.setHours(hours, minutes, 0, 0);
            return date;
        }

        function getDayNameByIndex(dayIndex) {
            const days = ['sunday', 'monday', 'tuesday', 'wednesday', 'thursday', 'friday', 'saturday'];
            return days[dayIndex];
        }

        function getDayDisplayName(dayName) {
            const names = {
                'sunday': 'Domingo',
                'monday': 'Lunes',
                'tuesday': 'Martes',
                'wednesday': 'Miércoles',
                'thursday': 'Jueves',
                'friday': 'Viernes',
                'saturday': 'Sábado'
            };
            return names[dayName] || dayName;
        }

        function generateId() {
            return Date.now().toString(36) + Math.random().toString(36).substr(2, 9);
        }

        function getStatusText(status) {
            const statusMap = {
                'pending': 'Pendiente',
                'confirmed': 'Confirmado',
                'completed': 'Completado',
                'cancelled': 'Cancelado'
            };
            return statusMap[status] || status;
        }

        // ============================================
        // INTERFAZ DE USUARIO
        // ============================================
        function showNotification(message, type = 'info') {
            console.log(`[${type.toUpperCase()}] ${message}`);
        }

        function showAlert(message, type = 'error') {
            if (type === 'success') {
                DOM.successAlert.textContent = message;
                DOM.successAlert.style.display = 'block';
                DOM.errorAlert.style.display = 'none';
            } else {
                DOM.errorAlert.textContent = message;
                DOM.errorAlert.style.display = 'block';
                DOM.successAlert.style.display = 'none';
            }
            
            setTimeout(() => {
                DOM.successAlert.style.display = 'none';
                DOM.errorAlert.style.display = 'none';
            }, 5000);
        }

        async function updateStats() {
            try {
                const today = new Date().toISOString().split('T')[0];
                
                const todaySnapshot = await db.collection('appointments')
                    .where('date', '==', today)
                    .where('status', 'in', ['pending', 'confirmed'])
                    .get();
                
                const pendingSnapshot = await db.collection('appointments')
                    .where('status', '==', 'pending')
                    .get();
                
                const confirmedSnapshot = await db.collection('appointments')
                    .where('status', '==', 'confirmed')
                    .get();
                
                const todayCount = todaySnapshot.size;
                const pendingCount = pendingSnapshot.size;
                const confirmedCount = confirmedSnapshot.size;
                
                const startOfWeek = new Date();
                startOfWeek.setDate(startOfWeek.getDate() - startOfWeek.getDay() + 1);
                const endOfWeek = new Date(startOfWeek);
                endOfWeek.setDate(endOfWeek.getDate() + 6);
                
                const weekSnapshot = await db.collection('appointments')
                    .where('date', '>=', formatDateForStorage(startOfWeek))
                    .where('date', '<=', formatDateForStorage(endOfWeek))
                    .where('status', 'in', ['pending', 'confirmed'])
                    .get();
                
                const weekCount = weekSnapshot.size;
                
                DOM.todayCount.textContent = `${todayCount} turno${todayCount !== 1 ? 's' : ''}`;
                DOM.weekCount.textContent = `${weekCount} turno${weekCount !== 1 ? 's' : ''}`;
                DOM.pendingCount.textContent = `${pendingCount} turno${pendingCount !== 1 ? 's' : ''}`;
                DOM.confirmedCount.textContent = `${confirmedCount} turno${confirmedCount !== 1 ? 's' : ''}`;
                
            } catch (error) {
                console.error('Error al actualizar estadísticas:', error);
            }
        }

        // ============================================
        // MANEJO DE MODALES - CORREGIDO
        // ============================================
        function openReservationModal() {
            DOM.reservationModal.style.display = 'flex';
            DOM.successAlert.style.display = 'none';
            DOM.errorAlert.style.display = 'none';
            
            DOM.reservationForm.reset();
            
            const today = new Date();
            if (AppState.flatpickrInstance) {
                AppState.flatpickrInstance.setDate(today, true);
            }
            
            updateSelectedDateDisplay(today);
            
            const formattedDate = formatDateForStorage(today);
            generateTimeSlots(formattedDate);
            
            setTimeout(() => {
                document.getElementById('clientName').focus();
            }, 300);
        }

        function closeReservationModal() {
            DOM.reservationModal.style.display = 'none';
        }

        function openLoginModal() {
            DOM.loginModal.style.display = 'flex';
            DOM.loginErrorAlert.style.display = 'none';
            setTimeout(() => {
                document.getElementById('adminPassword').focus();
            }, 300);
        }

        function closeLoginModal() {
            DOM.loginModal.style.display = 'none';
        }

        // ============================================
        // FUNCIONES DEL PANEL DE ADMINISTRACIÓN - CORREGIDAS
        // ============================================
        function handleLoginSubmit(e) {
            e.preventDefault();
            const password = document.getElementById('adminPassword').value;
            
            if (password === CONFIG.ADMIN_PASSWORD) {
                AppState.isAdmin = true;
                DOM.adminPanel.style.display = 'block';
                DOM.loginModal.style.display = 'none';
                
                if (!AppState.calendar) {
                    initCalendar();
                }
                
                showNotification('Acceso concedido al panel de administración', 'success');
            } else {
                DOM.loginErrorAlert.style.display = 'block';
                setTimeout(() => {
                    DOM.loginErrorAlert.style.display = 'none';
                }, 3000);
            }
        }

        function toggleBusinessHoursView() {
            if (DOM.businessHoursSection.style.display === 'none') {
                DOM.businessHoursSection.style.display = 'block';
                DOM.calendarSection.style.display = 'none';
                DOM.businessHoursBtn.innerHTML = '<i class="fas fa-calendar-alt"></i> Calendario';
            } else {
                DOM.businessHoursSection.style.display = 'none';
                DOM.calendarSection.style.display = 'block';
                DOM.businessHoursBtn.innerHTML = '<i class="fas fa-clock"></i> Horarios';
            }
        }

        function logoutAdmin() {
            AppState.isAdmin = false;
            DOM.adminPanel.style.display = 'none';
            
            if (AppState.appointmentsListener) {
                AppState.appointmentsListener();
                AppState.appointmentsListener = null;
            }
            
            showNotification('Sesión cerrada correctamente', 'success');
        }

        // ============================================
        // MODAL DE DETALLES DEL TURNO - FUNCIÓN CORREGIDA
        // ============================================
        function openAppointmentDetailsModal(appointment) {
            DOM.appointmentDetailsModal.style.display = 'flex';
            
            DOM.detailsInfo.innerHTML = '';
            DOM.detailsActions.innerHTML = '';
            
            const dateObj = new Date(appointment.date + 'T12:00:00');
            const formattedDate = dateObj.toLocaleDateString('es-ES', { 
                weekday: 'long', 
                day: 'numeric', 
                month: 'long', 
                year: 'numeric' 
            });
            
            const createdAt = new Date(appointment.createdAt);
            const formattedCreatedAt = createdAt.toLocaleDateString('es-ES', {
                day: 'numeric',
                month: 'numeric',
                year: 'numeric',
                hour: '2-digit',
                minute: '2-digit'
            });
            
            const details = `
                <div class="details-info">
                    <p><strong>Cliente:</strong> ${appointment.name}</p>
                    <p><strong>Teléfono:</strong> ${appointment.phone}</p>
                    <p><strong>Servicio:</strong> ${appointment.service}</p>
                    <p><strong>Fecha:</strong> ${formattedDate}</p>
                    <p><strong>Hora:</strong> ${appointment.time}</p>
                    <p><strong>Duración:</strong> ${appointment.duration} minutos</p>
                    <p><strong>Estado:</strong> <span class="status-badge status-${appointment.status}">${getStatusText(appointment.status)}</span></p>
                    <p><strong>Reservado el:</strong> ${formattedCreatedAt}</p>
                    ${appointment.notes ? `<p><strong>Notas:</strong> ${appointment.notes}</p>` : ''}
                </div>
            `;
            
            DOM.detailsInfo.innerHTML = details;
            
            // Botones sin la opción de cancelar
            const actions = `
                <div class="details-actions">
                    <button class="btn btn-small btn-success" onclick="confirmAppointment('${appointment.id}')">
                        <i class="fas fa-check"></i> Confirmar
                    </button>
                    <button class="btn btn-small btn-warning" onclick="completeAppointment('${appointment.id}')">
                        <i class="fas fa-check-double"></i> Completar
                    </button>
                    <button class="btn btn-small btn-secondary" onclick="closeAppointmentDetailsModal()">
                        <i class="fas fa-times"></i> Cerrar
                    </button>
                </div>
            `;
            
            DOM.detailsActions.innerHTML = actions;
        }

        function closeAppointmentDetailsModal() {
            DOM.appointmentDetailsModal.style.display = 'none';
        }

        function showNewAppointmentNotification() {
            DOM.newAppointmentNotification.style.display = 'block';
            setTimeout(() => {
                DOM.newAppointmentNotification.style.display = 'none';
            }, 5000);
        }

        function updateCalendarTitle(start, end, viewType) {
            if (start && end) {
                const options = { month: 'long', year: 'numeric' };
                if (viewType === 'dayGridMonth') {
                    DOM.calendarTitle.textContent = start.toLocaleDateString('es-ES', options);
                } else {
                    DOM.calendarTitle.textContent = `${start.toLocaleDateString('es-ES')} - ${end.toLocaleDateString('es-ES')}`;
                }
            }
        }

        // ============================================
        // FUNCIONES AUXILIARES PARA MANEJO DE TURNOS
        // ============================================
        async function confirmAppointment(id) {
            try {
                await db.collection('appointments').doc(id).update({
                    status: 'confirmed',
                    updatedAt: new Date().toISOString()
                });
                closeAppointmentDetailsModal();
                showNotification('Turno confirmado correctamente', 'success');
            } catch (error) {
                console.error('Error al confirmar turno:', error);
                showNotification('Error al confirmar turno', 'error');
            }
        }

        async function completeAppointment(id) {
            try {
                await db.collection('appointments').doc(id).update({
                    status: 'completed',
                    updatedAt: new Date().toISOString()
                });
                closeAppointmentDetailsModal();
                showNotification('Turno marcado como completado', 'success');
            } catch (error) {
                console.error('Error al completar turno:', error);
                showNotification('Error al completar turno', 'error');
            }
        }

        // ============================================
        // INICIALIZACIÓN DE LA APLICACIÓN
        // ============================================
        document.addEventListener('DOMContentLoaded', initApp);
        
        // Hacer funciones disponibles globalmente
        window.confirmAppointment = confirmAppointment;
        window.completeAppointment = completeAppointment;
        window.closeAppointmentDetailsModal = closeAppointmentDetailsModal;
    </script>
</body>
</html>
