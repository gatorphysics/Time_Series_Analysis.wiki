Welcome to the Time_Series_Analysis wiki!

The topic of this wiki is the application of time series analysis in climate research. One important part of climate research is the detection, estimation and prediction of trends and associated statistical and physical significance.  Simple linear regression is most commonly used to estimate the linear trend of climate variables. There are always some underlying assumptions associated with the estimates of trend and the statistical methods used for testing. For example, the Student t-test assumes the residuals have zero mean and constant variance. Further, a time series data may be de-seasonalized and/or pre-whitened prior to applying the regression. This is because a time series of N values may have fewer than N independent values due to serial correlation or seasonal effects. The estimate of the number of independent values is sometimes called the equivalent sample size. There are methodologies to estimate the number of independent values. It is this value that should be used in assessing the statistical significance in the Student t-test. We can deseasonalize the climate data by subtracting the seasonal cycle effect from the raw data. For example, the monthly mean value of a climate variable (such as temperature or humidity) in all years can be subtracted from each individual monthly data value to form a de-seasonalized data set. The pre-whitening procedure involves the separation of the auto correlation structure from the time series to obtain randomly distributed residuals. 

Given a linear trend derived from  a climate data time series, it is important to define the associated trend uncertainty. For a climate signal in time series

𝑌 = 𝛼 + 𝑚𝑡 + 𝑋.                                                                                             (1)

The trend uncertainty is dependent on 𝜎^2/Ne. 𝜎 is the variance of 𝑋, Ne is the equivalent sample size. Alternatively, The trend uncertainty can be evaluated as Var(m) = 𝜎^2*𝜏. 𝜏 is defined as the auto correlation time.𝜏 can be estimated by

𝜏 = 1 + 2Σ𝑤(j)*𝜌(j), 𝑤(j)= (1-j/N)(1-2j/N-2j^2/N^2 -1/N^2).                                                 (2)

N is the length of the data set, and 𝜌 is the autocorrelation function (ACF) which can be obtained by fitting the time series data using autoregressive and moving average models (ARMA). The choice of optimized model parameters is made based on the consideration for both the In-Sample fitting accuracy and the Out-of-Sample Forecasting accuracy. If we try to fit the time series data 𝑋(t) using a AR(p) model, 

𝑋(t) = 𝜇 + Σ 𝜙(i)𝑋(t-i) + 𝜺,                                                                               (3) 

the yule-walker equations (https://en.wikipedia.org/wiki/Autoregressive_model#Yule.E2.80.93Walker_equations) can be used to derive the model parameter 𝜙.  If we need to use more complicated ARMA(p,q) model to characterize the ARMA model, 

𝑋(t) = 𝜇 + Σ 𝜙(i)𝑋(t-i) + Σ 𝜃(i)Z(t-i) + 𝜺,                                                                 (4)

where Z(t-i) is the back-shifted random noise of 𝜺 and 𝜃 is the model parameter associated with the moving average process, we can use python, matlab or other language based statistical tools. No matter if a pure AR model or an ARMA model is used,  Akaike information criterion(AIC) can be used as the model selection criterion to find the optimized p (autoregression) and/or q (moving average) order.

𝐴𝐼𝐶(p,q) = 𝑁𝑙𝑜𝑔(𝜺/N) + 2(𝑝 + q + 1) N/(N-p-q-2).                                                             (5)
 
The model with lowest AIC value maximizes the likelihood function of the model. 

After the model parameter 𝜙 is determined, we can solve for auto correlation function 𝜌 and use analytical solutions defined by Eq. (2) to get 𝜏. However, the solution can be used very complicated for higher order ARMA models. A simple approximation can be used to estimate 𝜏 when we assume a AR(p) model,

𝜏 = Var(𝜺)/𝝈^2/(1-Σ𝝓(𝒊))^2,                                                                                   (6)

where 𝜺 is the fitting residual obtained by using the optimized model parameters. 𝝓 is the model parameter of the AR(p) model. For more complicated ARMA(p,q) models,

𝜏 = Var(𝜺)/𝝈^2/(1-Σ𝝓(𝒊))^2*[Σ𝜃(i)^2+ 2Σ𝑤(j)Σ𝜃(i)𝜃(i-j)].                                                      (7)


