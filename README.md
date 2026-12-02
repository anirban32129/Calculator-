# Calculator Suite

A set of self-contained, single-file HTML calculators that show the **full worked process**, not just the answer. Each file is standalone HTML/CSS/JavaScript — no build step, no dependencies. Open `index.html` to browse all of them.

## Files

| File | What it does |
|---|---|
| `index.html` | Hub page — links to every calculator below. |
| `step_by_step_calculator.html` | Real numbers: add, subtract, multiply, divide (n terms). Full column-method working — carries, borrows, long multiplication, long division. |
| `complex_calculator.html` | Complex number (a+bi) arithmetic (n terms). FOIL expansion, conjugates, real/imaginary breakdown. |
| `power_calculator.html` | X^Y for any real base/exponent. Repeated multiplication, nth roots (Newton's method), reciprocals for negative exponents. |
| `log_calculator.html` | log base y of x. Exact-match search (y^n = x) first, falls back to Newton's method convergence. |
| `factors_multiples_calculator.html` | Factors, prime factorization, and n multiples of a number. Also a **Common Factor/Multiple** mode (HCF & LCM) with five methods: prime factorization, long division (a = bq + r table), Euclidean algorithm (recursive gcd(a,b) = gcd(b, a mod b) chain), division/ladder (short division) method, and factor tree. |
| `fraction_calculator.html` | Fraction add/subtract/multiply/divide (n terms). Shows LCD conversion, cross work, and simplifying. |
| `distance_calculator.html` | Distance between two points, 2D or 3D. Substitution, radical simplification, decimal via Newton's method, plotted graph. |
| `radian_degree_calculator.html` | Radian ⇄ degree conversion. Exact π-fraction simplification (e.g. 135° = 3π/4) plus decimal value. |
| `percentage_calculator.html` | Five percentage modes: P% of N, X is what % of Y, find the whole, % change, increase/decrease by P%. |
| `decimal_fraction_calculator.html` | Decimal ⇄ fraction, both directions. Handles repeating decimals via `0.1(6)` notation and detects repeating cycles on the reverse conversion. |
| `equivalent_fraction_calculator.html` | Generate equivalent fractions, check if two fractions match, or solve for a missing numerator/denominator. |
| `order_checker.html` | Ascending/descending order checker. Real numbers compared exactly; complex numbers ordered by modulus, with a note on why ℂ has no true order. |
| `quadratic_calculator.html` | Solve Ax²+Bx+C=0. Discriminant, exact roots (rational, repeated, irrational with radical simplification, or complex), factored form, Vieta's formulas, and a parabola graph. |
| `linear_equation_calculator.html` | Solve a single-variable linear equation (Ax+B=Cx+D), or a 2×2 system in x,y via elimination or Cramer's rule. Flags no-solution and infinite-solution cases. |
| `cubic_calculator.html` | Solve Ax³+Bx²+Cx+D=0. Rational Root Theorem finds an exact root, synthetic division reduces to a quadratic (solved exactly). Falls back to a safeguarded Newton's method when no rational root exists. |
| `matrix_calculator.html` | Matrix add/subtract/multiply/divide, sizes up to 4×4 (whole numbers, decimals, or fractions). Add/subtract shows element-wise work; multiply shows each dot product; divide computes A × B⁻¹ via Gauss-Jordan elimination with every row operation shown, and flags singular (non-invertible) B. |
| `vector_calculator.html` | Vector add/subtract, dot product (with magnitudes and angle between vectors), cross product (3D only, with perpendicularity note), and scalar (factor) multiply/divide — 2D to 4D, whole numbers/decimals/fractions, component-wise steps shown. |
| `mean_median_mode_calculator.html` | Mean, median, and mode of a data set, with a toggle between **Raw Data** (an n-value list of whole numbers, decimals, or fractions — sum/count for the mean, sorted list for the median, full frequency table for the mode, handling ties and "no mode") and **Grouped Data / Class Intervals** (class-interval + frequency table — midpoint method for the mean, cumulative-frequency formula for the median, modal-class formula for the mode). |
| `permutation_combination_calculator.html` | P(n,r) and C(n,r) for whole-number n and r, with full factorial/descending-factor working (exact BigInt, handles large n). Optional with-repetition variants: nʳ for permutations, stars-and-bars C(n+r−1,r) for combinations. |
| `polygon_angle_calculator.html` | Interior/exterior angles of a polygon. Given n: interior angle sum (n−2)×180°, each interior/exterior angle (regular polygon). Given one interior or exterior angle: solves backwards for n, with a validity check for non-whole results, plus a drawn regular-polygon preview. |
| `mensuration_calculator.html` | Area &amp; perimeter for 8 flat shapes (square, rectangle, triangle via Heron's formula, circle, parallelogram, rhombus, trapezium, kite) and volume &amp; total surface area for 6 solids (cube, cuboid, cylinder, cone, sphere, hemisphere) — full formula substitution shown for every quantity. |
| `determinant_calculator.html` | Determinant of a square matrix, 1×1 to 5×5 (whole numbers, decimals, or fractions), via cofactor expansion along the first row — every minor, cofactor sign, and term shown recursively down to the 2×2 base case. Includes a Sarrus' Rule cross-check for 3×3. |
| `rotational_symmetry_calculator.html` | Order of rotational symmetry &amp; minimum rotation angle. Regular-polygon mode: enter n, get order = n and angle = 360°/n with a full table of matching rotation angles. Common-shape mode: 16 presets (circle, square, rectangle, rhombus, parallelogram, triangles, kite, trapeziums, regular pentagon/hexagon/octagon, ellipse, 5-pointed star) each with the geometric reasoning explained. |
| `std_deviation_calculator.html` | Variance and standard deviation of a data set, with a Population (σ, divide by n) / Sample (s, divide by n−1) toggle. Shows the mean, a full deviation table (x, x−x̄, (x−x̄)²), the sum of squared deviations, and the variance, then the standard deviation as an exact fraction or a simplified radical (with decimal approximation) via exact BigInt fraction arithmetic. |
| `trig_ratios_calculator.html` | All six trigonometric ratios (sin, cos, tan, cosec, sec, cot) for any angle, entered in degrees or radians (π expressions like `pi/6` or `3*pi/4` supported). Shows angle reduction to [0°, 360°), quadrant and reference angle, the ASTC sign rule, and exact surd values for standard angles (multiples of 30°/45°) alongside decimal approximations, or decimals only for non-standard angles. |
| `circle_equation_calculator.html` | Converts a circle between center-radius form and general form, with a mode toggle. **Center & Radius → General**: expands (x−h)²+(y−k)²=r² step by step into x²+y²+Dx+Ey+F=0. **General Form → Center & Radius**: completes the square to recover the center and r² exactly, then the radius as an exact value or simplified radical — with point-circle (r²=0) and imaginary-circle (r²<0) cases called out. Includes a small SVG plot of the circle. |
| `probability_calculator.html` | Probability with a three-way mode toggle. **Single Event**: P(E) = favorable ÷ total, plus the complement. **Combined Events**: P(A∪B) = P(A) + P(B) − P(A∩B), assuming independence when P(A∩B) isn't given, and flagging mutually exclusive events. **Conditional**: P(A\|B) = P(A∩B) ÷ P(B). All values as exact fractions with decimal approximations. |
| `binomial_theorem_calculator.html` | Binomial Theorem for (a+b)ⁿ (a, b as a coefficient times an optional single-letter variable, e.g. 2x or -3y), with a three-way mode toggle. **Full Expansion**: every term via C(n,r)·a^(n−r)·b^r, plus a binomial-coefficient table. **Specific Term**: finds T_k for a chosen 1-indexed term number. **Middle Term(s)**: one middle term for even n, two for odd n. All coefficients computed exactly via BigInt. |
| `set_theory_calculator.html` | Union, intersection, both differences (A−B, B−A), symmetric difference, subset relationships (A⊆B, B⊆A, A=B), and — when a universal set U is given — complements A′/B′ with De Morgan's laws verified both ways, for two comma-separated sets. Includes a two-circle Venn diagram with each region's elements shown directly. |
| `partial_fractions_calculator.html` | Partial fraction decomposition of P(x)/Q(x) where Q(x) is a product of linear factors (distinct or repeated, e.g. (x−1)²(x+2)). Handles improper fractions via polynomial long division first, shows the "clear denominators" equation in factored form, demonstrates the cover-up (Heaviside) substitution for each factor's top coefficient, and solves the full linear system exactly (BigInt-fraction Gaussian elimination) for repeated-factor constants. |
| `interest_calculator.html` | Simple interest, compound interest, or a side-by-side comparison, with a three-way mode toggle. **Simple Interest**: SI = PRT/100. **Compound Interest**: choice of annually/half-yearly/quarterly/monthly compounding, a period-by-period growth table, and correct handling of fractional years. **Compare**: shows SI, CI, and the difference CI−SI. All values as exact fractions with 2-decimal approximations. |
| `profit_loss_calculator.html` | Profit/loss problems with a four-way mode toggle. **P/L from CP & SP**, **Find SP** from CP and a profit/loss %, **Find CP** from SP and a profit/loss %, and **Discount(s) on MP** with successive discounts, a step-by-step price table, total discount amount, and effective discount %. All values as exact fractions. |
| `ratio_proportion_calculator.html` | Ratio and proportion with a three-way mode toggle. **Simplify Ratio** (including fractional terms, cleared via LCM then reduced via GCD), **Solve Proportion** a:b = c:d for whichever term is blank via cross multiplication, and **Divide in Ratio** with a shares table. All values as exact fractions. |
| `unit_conversion_calculator.html` | Converts between units of length, mass, time, area, volume, speed, and temperature. Linear categories are derived exactly (BigInt fractions) from internationally defined constants — e.g. inch = 0.0254 m, pound = 0.45359237 kg — so every derived unit (foot, mile, acre, mph, etc.) is exact. Temperature uses its proper affine formulas (°F = °C×9/5+32, K = °C+273.15). |
| `base_converter_calculator.html` | Converts numbers between any two bases from 2 to 36 (with Bin/Oct/Dec/Hex quick picks), including negative numbers and fractional parts. Shows positional expansion to decimal (exact BigInt fractions), repeated division for the integer part, and repeated multiplication for the fractional part, flagging non-terminating expansions truncated at 20 digits. |
| `prime_numbers_calculator.html` | Prime numbers with a three-way mode toggle. **Is it prime?**: trial division by 2, 3, then 6k±1 up to √n for numbers up to 10¹², giving the smallest factor and n = d × q for composites (1 is neither prime nor composite). **Sieve up to n**: Sieve of Eratosthenes up to 200 with each round's crossed-out multiples and a colour-coded grid. **Primes in a range**: all primes and twin-prime pairs between two limits (up to 100,000). |

## Design

All calculators share one visual language (dark theme, `--accent`/`--accent2` teal/blue palette, monospace step output) so they feel like one product, but each file is fully independent — copy any single one out and it still works on its own. A shared `.site-nav` header (🧮 Calculator Suite → Home) sits at the top of every page.

## SEO / publishing

Every page has:
- A descriptive `<title>` and `<meta name="description">`
- A self-referencing `<link rel="canonical">`
- An entry in `sitemap.xml`

`robots.txt` allows all crawlers and points to the sitemap.

**Before going live:** all canonical URLs and `sitemap.xml` currently use the placeholder `https://example.com/`. Find-and-replace that with your real domain (or GitHub Pages URL, e.g. `https://username.github.io/repo-name`) in every `.html` file, `sitemap.xml`, and `robots.txt` before publishing — otherwise search engines will be told the canonical copy of every page lives on example.com.

### Publishing to GitHub Pages
1. Push this folder to a GitHub repo.
2. Repo Settings → Pages → deploy from the branch containing these files (root).
3. Update the placeholder domain (see above) to your actual `https://<username>.github.io/<repo>/` or custom domain, then commit again.
4. If using a custom domain, add a `CNAME` file containing just the domain, and configure DNS at your registrar.
5. Google Search Console → add the property → verify ownership → submit `sitemap.xml`.

## Usage

Just open any `.html` file in a browser. Keep all files in the same folder — the nav and `index.html`'s links are relative.

## Editing

Each file is plain HTML with inline `<style>` and `<script>` — no bundler, no external JS files. Find the relevant function (e.g. `computeCommonEuclid`, `fracAddSub`, `computePower`) and edit directly.
