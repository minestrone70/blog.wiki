la piattaforma crea un sensore binario se durante la durata di osservazione 'sensor duration' il valore si è mosso in media con un rate superiore a min_gradient

per la distanza meglio usare gli attributi degli oggetti proximity

```binary_sensor:
- platform: trend
    sensors:
      in_avvicinamento:
        entity_id: input_number.test #test  che simula una distanza
        sample_duration: 120
        max_samples: 120
        min_gradient: -4.18 #[m/s] equivale a 15 km/h


      in_allontanamento:
        entity_id: input_number.test
        sample_duration: 120
        max_samples: 120
        min_gradient: 4.18
        #device_class: heat```