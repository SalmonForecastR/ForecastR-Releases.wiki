() denotes models not planned for the current phase

```
                                                                   
                                                                     |--- Simple
                                                                     |--- (GLM SibReg)
                                                      |--- No Cov ---|--- LogPower
                                                      |              |--- Kalman Filtered
                                 |--- Sib Reg     --- |
                                 |                    |              |--- Simple (= complex?)
                                 |                    |--- Cov    ---|--- (LogPower)
                                 |                                   |--- (Kalman)
             |--- With Age    ---|                            
             |                   |                                   |--- ARIMA  
             |                   |--- Time Series -------------------|--- Exp Smooth 
             |                   |                                   |--- (Kalman Filter)
             |                   |
             |                   |                                 
             |                   |--- Naive       -------------------|--- Generic Naive
             |                                                                                                            
             |
START------- |
             |                                                       |--- ARIMA  
             |                   |--- Time Series -------------------|--- Exp Smooth 
             |--- Without Age ---|
                                 |                                
                                 |--- Naive       -------------------|--- Generic Naive
                                                                  
                                                                        

```