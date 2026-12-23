# Northbrook Downtown TIF tax calculator

An interactive estimate of the property tax effects of the proposed Downtown tax increment financing (TIF) district on homeowners in Northbrook School Districts 28 and 30, and of the levy growth the taxing bodies would forgo, TY2027 to TY2050. It is based on a draft designation report; the public hearing is January 26, 2027.

Open `index.html` in a browser, or visit the GitHub Pages site for this repository.

## Method

- Parcels: the 113 PINs in Table A-2 of the Downtown Redevelopment Project Area TIF Designation Report (draft, August 11, 2026), base tax year 2025.
- Tax data: [PTAXSIM](https://github.com/ccao-data/ptaxsim) v2025.0.0 (Cook County Assessor's Office). A recreation of PTAXSIM's `tax_bill()` matches the area's actual TY2025 bills to within $0.06 per parcel.
- Term: adoption in 2027 (the Village's schedule) runs the TIF through TY2050 under 65 ILCS 5/11-74.4-3.5(a). The report's 2026 assumption (TY2026 to TY2049) is available as an option.
- Levies: each body follows its TY2006 to TY2025 levy history. Districts 28, 30 and 225 and Oakton levied at the full limit the Property Tax Extension Limitation Law (PTELL) allows in every year, the Park District in 18 of 20 and Road and Bridge in 16, so the part of their levies under the cap grows by inflation plus new property, with and without the TIF. The part outside the cap, mostly bond payments, stays at its TY2025 dollar amount. The home-rule bodies (Cook County, Consolidated Elections, the Village and its library) and the capped bodies that usually levy below the limit keep the same levy either way.
- The total for a home is the extra tax from higher rates under current law, plus what it would pay if the capped bodies raised their levies to make up the revenue the TIF keeps from them.
- Every figure compares the same downtown growth with the TIF and without it. It doesn't test the designation report's finding that the redevelopment most likely wouldn't happen without public money.
- The TIF's revenue always equals the tax shift on property owners plus the levy growth that capped bodies forgo.
- Meadow Plaza tab: new school revenue D28 and D225 would lose if Pulte's 150-condo plan were built inside the TIF, using the values in Pulte's fiscal study and only the part of each district's rate that is under the PTELL cap. It also explains the payment the TIF Act requires for new students living in TIF-assisted housing (65 ILCS 5/11-74.4-3(q)(7.5)(B)): new students times the district's per capita tuition cost, less any added state aid, capped each year at 27% (D28) or 13% (D225) of the condos' tax increment. It shows a one-year example and the cap for every year.
- Not modeled here: statutory school payments and capital-cost payments from the TIF fund (modeled in the companion spreadsheet), the effect of levy abatements on future PTELL limits, the Northbrook Court II TIF, special service areas and appeals. Results are estimates, not tax bills.

Independent analysis. Not produced by or affiliated with the Village of Northbrook or any taxing body.
