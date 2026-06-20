# Database Schema
Modellizzare la struttura di una tabella per memorizzare tutti i dati riguardanti delle auto usate messe in vendita da un concessionario

# Table name: cars

- id : PRIMARY_KEY  BINGINT                 UNIQUE AUTO_INCREMENT NOT NULL
- model :           VARCHAR(255)            NOT NULL
- category? :       VARCHAR(150)            NOT NULL
- year :            YEAR                    NOT NULL
- plot :            TEXT                    NULL
- port_number :     TINYINT                 DEFAULT NULL
- price:            DECIMAL(10, 2)          NULL
- n_owners:         TINYINT                 NULL
- trazione:         VARCHAR(20)             DEFAULT NULL
- photos:           VARCHAR(255)            NOT NULL
- alimentazione:    VARCHAR(10)             NULL  
- km:               MEDIUMINT               NULL
- color:            VARCHAR(50)             NULL
- is_available      TINYINT                 NOT NULL
- cavalli:          SMALLINT                NOT NULL         