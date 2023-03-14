  - platform: trend
    sensors:
      in_avvicinamento:
        entity_id: input_number.test
        sample_duration: 120
        max_samples: 120
        min_gradient: -4.18


      in_allontanamento:
        entity_id: input_number.test
        sample_duration: 120
        max_samples: 120
        min_gradient: 4.18
        #device_class: heat