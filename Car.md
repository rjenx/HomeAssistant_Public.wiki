This integration is [BMW Connected Drive](https://www.home-assistant.io/integrations/bmw_connected_drive), the integration has proven to be unreliable and problematic with frequent errors appearing in the logs due often to API issues with BMW. However the integration does provide significant functionality for remote car management. Including fuel, lock and window status, maintenance and air con controls.

## AUTOMATIONS

One annoyance with my particular model of BMW is the locks don't automatically engage when the key is out of the car. So on occasion I left the doors unlocked and they stay unlocked. I created this automation to remind me if I am at home that the door is unlocked after 10 minutes of inactivity and to lock the doors if they remain unlocked for 20 minutes. 

### car unlocked at home and not relocked

The first automation to trigger is an announcement, if the door locks remain unlocked and the vehicle is at home, an announcement is made to the SONOS system. This reminder is to avoid the car locking when I am doing something on the drive. 

    `trigger:
      - platform: state
        entity_id: binary_sensor.car_door_lock_state
        to: 'on'
        for: 
          minutes: 10
    condition: 
      - condition: state
        entity_id: device_tracker.car
        state: 'home'   
    action: 
      - service: homeassistant.turn_off
        entity_id: lock.car_lock
      - delay: 3
      - service: sonos.snapshot
        entity_id: media_player.living_room_sonos
      - service: tts.cloud_say
        data:
          entity_id: media_player.living_room_sonos
          message: 'The car has been unlocked for 5 minutes'
          options:
            gender: female
          language: en-GB
      - delay: 3
      - service: sonos.restore
        entity_id: media_player.living_room_sonos`

Its a bit clunky, and I want to improve the automation. However while the integration is not reliable and in the absence of a viable alternative strategy this is what I have put in place, along with the next automation which, theoretically, locks the doors after 20 mins of inactivity. 

### car arrive home and not locked

The trigger is a state of my car tracker, that it is in the home zone for 20 minutes, conditional on the door state is unlocked. The automation attempts to lock the door and announce on the home SONOS that the door(s) were unlocked. The announcement is to ensure I check the locking completed successfully as the integration can sometimes fail to update the lock status. 

    `trigger:
      - platform: state
        entity_id: device_tracker.car
        to: 'home'
        for:
          minutes: 20
    condition:
      - condition: state
        entity_id: binary_sensor.car_door_lock_state
        state: 'on'
    action: 
      - service: homeassistant.turn_on
        entity_id: lock.car_lock
      - delay: 3
      - service: sonos.snapshot
        entity_id: media_player.living_room_sonos
      - service: tts.cloud_say
        data:
          entity_id: media_player.living_room_sonos
          message: 'The car has been locked'
          options:
            gender: female
          language: en-GB
      - delay: 3
      - service: sonos.restore
        entity_id: media_player.living_room_sonos`

### 

## SCRIPTS

None

## FUTURE

No current plans for changes. 



## OTHER


