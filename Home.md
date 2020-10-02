##Regressão Linear Multivariada
#Passar as variáveis categóricas para dummies

#df_cpf = base_rh.merge(base_proctrab, left_on='rh_CPF', right_on='proc_CPF') Inner join (Default)

rg = pd.get_dummies(rg)
rg = base_rh[['IDADE','SEXOFUNC','DEPTID', 'NOMECRGP', 'DESCNIVELCRG','BAIRRO', 'ESTADO','Processo']]
s = base_rh[['SEXOFUNC']]

d = pd.get_dummies(s)
d.head()rg = base_rh[['IDADE','SEXOFUNC','DEPTID', 'NOMECRGP', 'DESCNIVELCRG','BAIRRO', 'ESTADO','Processo']]
s = base_rh[['SEXOFUNC']]

d = pd.get_dummies(s)
d.head()

#Colocar tempo de serviço
#Ver como está tratando o missing
X = rg[['IDADE','Unemployment_Rate']] 
Y = rg['Processo']
 
with sklearn
regr = linear_model.LinearRegression()
regr.fit(X, Y)

print('Intercept: \n', regr.intercept_)
print('Coefficients: \n', regr.coef_)

with statsmodels
X = sm.add_constant(X) adding a constant
 
model = sm.OLS(Y, X).fit()
predictions = model.predict(X) 
 
print_model = model.summary()
print(print_model)
