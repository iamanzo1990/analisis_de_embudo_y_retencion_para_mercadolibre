# analisis_de_embudo_y_retencion_para_mercadolibre
Funnel and Retention Analysis for MercadoLibre

Analysis of MercadoLibre's conversion funnel and cohort retention in 2025, to identify at which stage the most users are lost and how to improve their retention on the platform.
The tools used are SQL (CTEs, aggregations and cohort calculations) and an Excel sheet with the results and the Executive Report (C→F→I: Context → Finding → Implication).

Executive summary

Context & objective:

Central questions of the analysis: at which stage of the purchase process are the most users lost? and how well are users retained over time?

The analysis shows that the biggest loss occurs when moving from selecting a product to adding it to the cart, and that retention drops sharply after the first week in every country, with a very similar pattern across them.

Data coverage:

- Conversion funnel: events from January 1 to August 31, 2025 (mercadolibre_funnel), for 10 Latin American countries: Argentina, Bolivia, Brazil, Chile, Colombia, Ecuador, Mexico, Paraguay, Peru and Uruguay.

- Retention: users who signed up in 2025, grouped by monthly cohort (January–August) and measured at D7, D14, D21 and D28 (mercadolibre_retention).

Methodology:

Funnel: built with CTEs, counting the users who reach each stage of the Macro Journey: first_visit → select_item/select_promotion → add_to_cart → begin_checkout → add_shipping_info → add_payment_info → purchase. Conversion was calculated overall and by country.

Retention: users were grouped by signup month (cohort) and by country, and the percentage active at D7, D14, D21 and D28 was calculated from day_after_signup and active.

The results are organized in four tabs: 
-Embudo General (overall funnel), 
-Embudo General x Pais (funnel by country), 
-Retencion x Cohort (retention by cohort) and 
Retencion x Pais (retention by country), plus 
-Informe Ejecutivo (executive report).

The most important patterns are:

- The biggest drop in the funnel is between select_item and add_to_cart (about 86% of users are lost).
- Uruguay has the highest final conversion (4.5%), while Paraguay does not reach begin_checkout, and Colombia and Ecuador record no purchases. Some countries have very small samples, so these figures should be interpreted with caution.
- In retention, Brazil leads at D7, Mexico at D14 and D21, and Peru at D28; Ecuador has the lowest retention at D7.
- The January–July cohorts behave very similarly. The August cohort is much lower (D7 = 70.8%, D28 = 0.2%), probably because it had not yet completed its observation window.

Recommendations

It is recommended to prioritize the add_to_cart stage, since it is where the largest share of users is lost. To improve conversion in Paraguay and countries with similar trends, incentives such as a 15% discount on the second purchase are proposed. For retention, it is suggested to introduce gamification or rewards for continued use, especially during the summer months (July and August), to prevent the decline in activity after the first 28 days.

Limitations

- Some countries have very few users in the funnel, so their rates vary widely.
- The August cohort does not have complete data for D21 and D28, and should not be compared directly with the others.
- The funnel was not segmented by device or traffic source (device_category, referral_source), which could explain the drop at add_to_cart.
