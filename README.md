# Northbrook Downtown TIF tax calculator

An interactive estimate of how much more homeowners in Northbrook School Districts 28 and 30 would pay in property taxes because of the proposed Downtown tax increment financing (TIF) district, TY2026 to TY2049.

Open `index.html` in a browser, or visit the GitHub Pages site for this repository.

## Method

- Parcels: the 113 PINs in Table A-2 of the Downtown Redevelopment Project Area TIF Designation Report (draft, August 11, 2026), base tax year 2025.
- Tax data: [PTAXSIM](https://github.com/ccao-data/ptaxsim) v2025.0.0 (Cook County Assessor's Office). A recreation of PTAXSIM's `tax_bill()` matches the area's actual TY2025 bills to within $0.06 per parcel.
- Each taxing body's levy is held the same with and without the TIF. With the TIF, only the frozen downtown value counts in each body's tax base, so tax rates rise for everyone else.
- Not modeled: PTELL limits on levy growth from new property, special service areas, appeals and any change in levies caused by new development. Results are estimates, not tax bills.

Independent analysis. Not produced by or affiliated with the Village of Northbrook or any taxing body.
