# DataCamp-Project-Impact-Analysis-of-GoodThought-NGO-Initiatives
Link to Workbook; 
![ngo_project_image](ngo_project_image.jpg)

GoodThought NGO has been a catalyst for positive change, focusing its efforts on education, healthcare, and sustainable development to make a significant difference in communities worldwide. With this mission, GoodThought has orchestrated an array of assignments aimed at uplifting underprivileged populations and fostering long-term growth.

This project offers a hands-on opportunity to explore how data-driven insights can direct and enhance these humanitarian efforts. In this project, you'll engage with the GoodThought PostgreSQL database, which encapsulates detailed records of assignments, funding, impacts, and donor activities from 2010 to 2023. This comprehensive dataset includes:

- **`Assignments`:** Details about each project, including its name, duration (start and end dates), budget, geographical region, and the impact score.
- **`Donations`:** Records of financial contributions, linked to specific donors and assignments, highlighting how financial support is allocated and utilized.
- **`Donors`:** Information on individuals and organizations that fund GoodThought’s projects, including donor types.

Refer to the below ERD diagram for a visual representation of the relationships between these data tables:
<img src="erd.png" alt="ERD" width="50%" height="50%">


You will execute SQL queries to answer two questions, as listed in the instructions. Good luck!
!<img width="835" height="450" alt="datacamp schema1" src="https://github.com/user-attachments/assets/35086a90-5b7d-4cc9-bfe0-0623559ca5aa" />

```
-- highest_donation_assignments
WITH donation_details as (
	SELECT
		ROUND(SUM(da.amount),2 ) AS rounded_total_donation_amount,
		a.assignment_name,
		a.region,
		d.donor_type
	FROM 
		donations da
	JOIN assignments a ON da.assignment_id = a.assignment_id
	JOIN donors d ON da.donor_id = d.donor_id
	GROUP BY
		a.assignment_name, a.region, d.donor_type
)
SELECT 
	assignment_name,
	region,
	rounded_total_donation_amount,
	donor_type
FROM 
	donation_details
ORDER BY 
	rounded_total_donation_amount DESC
LIMIT 5;
```



```
- top_regional_impact_assignments
WITH donation_counts AS (
	SELECT
		assignment_id,
		COUNT(donation_id) AS num_total_donations
	FROM
		donations
	GROUP BY 
		assignment_id
),
ranked_assignments AS (
	SELECT 
		a.assignment_name,
		a.region,
		a.impact_score,
		dc.num_total_donations,
		ROW_NUMBER() OVER (PARTITION BY a.region ORDER BY a.impact_score DESC) AS rank_in_region
	FROM 
		assignments a
	JOIN
		donation_counts dc ON a.assignment_id = dc.assignment_id
	WHERE
		dc.num_total_donations > 0
)
SELECT
	assignment_name,
	region,
	impact_score,
	num_total_donations
FROM 
	ranked_assignments
WHERE
	rank_in_region = 1
```

