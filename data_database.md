INSERT INTO athlete (trainer_id, first_name, last_name, document, email, birth_date, phone) VALUES
(1, 'Carlos', 'Ramírez', '10234567', 'carlos.ramirez@email.com', '1995-03-14', '3101234567'),
(1, 'Laura', 'Gómez', '10234568', 'laura.gomez@email.com', '1998-07-22', '3112345678'),
(1, 'Andrés', 'Torres', '10234569', 'andres.torres@email.com', '1993-11-05', '3123456789'),
(1, 'Valentina', 'Herrera', '10234570', 'valentina.herrera@email.com','2000-01-30', '3134567890'),
(1, 'Sebastián', 'Morales', '10234571', 'sebastian.morales@email.com','1997-06-18', '3145678901'),
(1, 'Daniela', 'Vargas', '10234572', 'daniela.vargas@email.com', '1996-09-03', '3156789012'),
(1, 'Felipe', 'Castillo', '10234573', 'felipe.castillo@email.com', '1994-04-27', '3167890123'),
(1, 'Camila', 'Ospina', '10234574', 'camila.ospina@email.com', '1999-12-11', '3178901234');

INSERT INTO workout_plan (athlete_id, trainer_id, name, description, start_date, end_date) VALUES
(1, 1, 'Plan 10K Carlos', 'Preparación para carrera de 10K, enfoque en ritmo y resistencia', '2026-03-15', '2026-05-15'),
(2, 1, 'Plan 21K Laura', 'Preparación para media maratón, construcción de volumen progresivo', '2026-03-15', '2026-06-15'),
(3, 1, 'Plan Maratón Andrés', 'Preparación para maratón completo, base aeróbica de 16 semanas', '2026-03-15', '2026-07-15'),
(4, 1, 'Plan 10K Valentina', 'Preparación para carrera de 10K con trabajo de fuerza complementario', '2026-03-15', '2026-05-15'),
(5, 1, 'Plan 21K Sebastián', 'Preparación para media maratón, series de velocidad y tiradas largas', '2026-03-15', '2026-06-15'),
(6, 1, 'Plan Maratón Daniela', 'Preparación para maratón completo con semanas de recuperación activa', '2026-03-15', '2026-07-15'),
(7, 1, 'Plan 10K Felipe', 'Preparación para carrera de 10K, mejora de VO2 máx y umbral anaeróbico', '2026-03-15', '2026-05-15'),
(8, 1, 'Plan 21K Camila', 'Preparación para media maratón con énfasis en fuerza y técnica de carrera','2026-03-15', '2026-06-15');

INSERT INTO athlete (trainer_id, first_name, last_name, document, email, birth_date, phone) VALUES
(1, 'Santiago', 'Mejía', '10234575', 'santiago.mejia@email.com', '1992-08-15', '3189012345'),
(1, 'Mariana', 'Pineda', '10234576', 'mariana.pineda@email.com', '2001-05-23', '3190123456');

INSERT INTO workout_plan (athlete_id, trainer_id, name, description, start_date, end_date) VALUES
(9, 1, 'Plan Maratón Santiago', 'Preparación para maratón completo, base aeróbica de 16 semanas', '2026-03-15', '2026-07-15'),
(10, 1, 'Plan 21K Mariana', 'Preparación para media maratón, construcción de volumen progresivo', '2026-03-15', '2026-06-15');

-- =====================================================
-- PAYMENTS — February & March 2026
-- athlete_id 1–10, trainer_id 1
-- Amounts by plan type:
--   10K  → 130,000–150,000
--   21K  → 160,000–175,000
--   Marathon → 190,000–200,000
-- February: pagado or vencido (past due)
-- March:    pendiente or pagado
-- =====================================================
INSERT INTO payment (athlete_id, trainer_id, amount, due_date, paid_at, status, notes) VALUES
-- Carlos — Plan 10K — 130,000
(1, 1, 130000.00, '2026-02-28', '2026-02-15 10:30:00+00', 'pagado',    'Pago febrero — transferencia bancaria'),
(1, 1, 130000.00, '2026-03-31', NULL,                      'pendiente', 'Pago marzo'),

-- Laura — Plan 21K — 160,000
(2, 1, 160000.00, '2026-02-28', '2026-02-20 09:15:00+00', 'pagado',    'Pago febrero — transferencia bancaria'),
(2, 1, 160000.00, '2026-03-31', '2026-03-05 11:00:00+00', 'pagado',    'Pago marzo anticipado'),

-- Andrés — Plan Maratón — 200,000
(3, 1, 200000.00, '2026-02-28', NULL,                      'vencido',   'Pago febrero pendiente sin cancelar'),
(3, 1, 200000.00, '2026-03-31', NULL,                      'pendiente', 'Pago marzo'),

-- Valentina — Plan 10K — 140,000
(4, 1, 140000.00, '2026-02-28', '2026-02-25 14:00:00+00', 'pagado',    'Pago febrero — efectivo'),
(4, 1, 140000.00, '2026-03-31', NULL,                      'pendiente', 'Pago marzo'),

-- Sebastián — Plan 21K — 170,000
(5, 1, 170000.00, '2026-02-28', NULL,                      'vencido',   'Pago febrero sin cancelar — contactar'),
(5, 1, 170000.00, '2026-03-31', NULL,                      'pendiente', 'Pago marzo'),

-- Daniela — Plan Maratón — 190,000
(6, 1, 190000.00, '2026-02-28', '2026-02-10 08:45:00+00', 'pagado',    'Pago febrero — transferencia bancaria'),
(6, 1, 190000.00, '2026-03-31', '2026-03-10 09:30:00+00', 'pagado',    'Pago marzo'),

-- Felipe — Plan 10K — 150,000
(7, 1, 150000.00, '2026-02-28', '2026-02-28 17:00:00+00', 'pagado',    'Pago febrero — último día'),
(7, 1, 150000.00, '2026-03-31', NULL,                      'pendiente', 'Pago marzo'),

-- Camila — Plan 21K — 175,000
(8, 1, 175000.00, '2026-02-28', NULL,                      'vencido',   'Pago febrero vencido — acordar fecha'),
(8, 1, 175000.00, '2026-03-31', NULL,                      'pendiente', 'Pago marzo'),

-- Santiago — Plan Maratón — 200,000
(9, 1, 200000.00, '2026-02-28', '2026-02-18 12:00:00+00', 'pagado',    'Pago febrero — transferencia bancaria'),
(9, 1, 200000.00, '2026-03-31', NULL,                      'pendiente', 'Pago marzo'),

-- Mariana — Plan 21K — 165,000
(10, 1, 165000.00, '2026-02-28', '2026-02-22 16:30:00+00', 'pagado',   'Pago febrero — transferencia bancaria'),
(10, 1, 165000.00, '2026-03-31', NULL,                      'pendiente','Pago marzo');
