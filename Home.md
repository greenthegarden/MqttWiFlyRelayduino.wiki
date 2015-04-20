Welcome to the MqttWiFlyRelayduino wiki!


The system operators automatically via alarms (based on TimeAlarms). In addition, the relays can controlled via the following MQTT topics:

all/control/dst: if 
                                          time_request,     // idx = 1
                                          state_request,    // idx = 2
                                          duration_request, // idx = 3
                                          timer_stop,       // idx = 4
                                          alarms_control,   // idx = 5
                                          relay_control,    // idx = 6
                                          duration_control
