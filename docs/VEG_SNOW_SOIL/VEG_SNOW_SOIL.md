# Vegetation-Snow-Soil Parameters

This model computes active microwave backscatter for four related land-cover
scenarios: bare soil, snow over soil, vegetation over soil, and vegetation over
snow-covered soil. The coupled calculation uses VART, DMRT, AIEM, and OH
components through the joint model.

## Inputs

Array inputs may be supplied as one-dimensional arrays. The model evaluates
the Cartesian product of the sweep axes.

### Observation Parameters

| Variables/Parameters | Definition | Unit | Size |
| --- | --- | --- | --- |
| `name` | Internal study label. |  | scalar |
| `output_var` | Default: `sigma`. Active backscatter output. |  | scalar |
| `fGHz` | Radar frequency. | GHz | scalar |
| `incidence_deg` | Monostatic incident angle; `0 <= incidence_deg < 90`. | deg | scalar |

### Soil Parameters

| Variables/Parameters | Definition | Unit | Size |
| --- | --- | --- | --- |
| `soil_moisture` | Volumetric soil-water fraction. |  | scalar/array |
| `clay_fraction` | Soil clay fraction. |  | scalar |
| `rms_ground_cm` | RMS ground roughness height. | cm | scalar |
| `aiem_correlation_ratio` | AIEM correlation length divided by RMS roughness; valid range is `[4, 15]`. | ratio | scalar |
| `aiem_roughness_type` | AIEM correlation function (`1` Gaussian, `2` exponential). | code | scalar |

### Snow Parameters

| Variables/Parameters | Definition | Unit | Size |
| --- | --- | --- | --- |
| `snow_depth_cm` | Total snow depth. | cm | scalar/array |
| `snow_layer_fractions` | Top-to-bottom fractions of total snow depth for each layer. | fraction | scalar/array |
| `snow_fv` | Snow-layer ice-volume/LUT parameter. |  | scalar/array |
| `snow_zp` | Snow-layer `zp` LUT parameter. |  | scalar/array |
| `snow_kc` | Snow-layer `kc` LUT parameter. |  | scalar/array |
| `snow_wet` | Snow liquid-water fraction used by the LUT selector. | fraction | scalar |
| `snow_film` | Snow film/LUT selector parameter. |  | scalar/array |
| `snow_temperature_K` | Snow temperature metadata/input. | K | scalar/array |
| `snow_rms_top_cm` | Snow top-interface RMS roughness; the coupled default is `0`. | cm | scalar |
| `snow_theta_deg` | Snow-boundary polar-angle grid; it must include `incidence_deg`. | deg | array |
| `snow_phis_deg` | Snow-boundary relative-azimuth grid. | deg | array |
| `snow_Nquad` | Polar quadrature node count; positive even integer. | count | scalar |
| `snow_Mmax` | Fourier harmonic cutoff. | order | scalar |
| `snow_nphs_phase` | Phase-matrix azimuth sampling count. | count | scalar |
| `snow_enforce_reciprocity` | Enforce reciprocal snow-boundary response. | flag | boolean |

### Vegetation Parameters

| Variables/Parameters | Definition | Unit | Size |
| --- | --- | --- | --- |
| `NA` | Vegetation number-density scale. | scale | scalar/array |
| `vegetation_height_m` | Canopy height applied to the scatterer template. | m | scalar |
| `include_incoherent` | Include the incoherent canopy contribution (`1` or `0`). | flag | scalar |
| `leaf_density_scale` | Additional density scale applied to the leaf row. | scale | scalar |
| `scatterer_template` | Nine-column VART rows: `type, VM, L_m, D_m, beta1_deg, beta2_deg, bottom_m, top_m, density`. | mixed | matrix |
| `scatterer_names` | Name for each scatterer-template row. |  | array |
| `scatterers_fixed` | Optional final nine-column scatterer matrix; requires exactly one `NA` value. | mixed | matrix/empty |

### Scenario and Cache Parameters

| Variables/Parameters | Definition | Unit | Size |
| --- | --- | --- | --- |
| `scenarios` | Selected scenario names from the four supported scenarios below. |  | array |
| `cache_vegetation_version` | Vegetation single-particle cache identity. |  | scalar |
| `cache_allow_legacy_SP_cache` | Allow compatible legacy vegetation caches. | flag | boolean |
| `cache_snow_boundary_version` | Snow-boundary cache identity. |  | scalar |
| `cache_aiem_boundary_version` | Vegetation-soil AIEM cache identity. |  | scalar |

Snow-layer parameters may be scalar or have one value per layer. The public
wrapper derives `depth_cm` from `snow_depth_cm` and
`snow_layer_fractions`, and derives the boundary incident angle from
`incidence_deg`; those derived API fields are not separate user inputs.
`scatterer_template` is used with `NA` and `leaf_density_scale` unless
`scatterers_fixed` is supplied.

The default is a simple two-layer case adapted from the source test
`vegetation_vrt_zhang2026/examples/sensitivity/run_four_sensitivity_figures_20261025.m`.
That test uses 25 cm of snow in top-to-bottom layers `[5, 20]` cm. The public
inputs express the same layers as `snow_depth_cm=25` and
`snow_layer_fractions=[0.2, 0.8]`, with `snow_fv=[0.30, 0.30]`,
`snow_zp=[1.2, 1.2]`, `snow_kc=[10000, 10000]`, `snow_film=[100, 100]`,
and `snow_temperature_K=[273.25, 273.25]`.

## Scenarios

| Scenario | Canopy | Lower boundary / ground model |
| --- | --- | --- |
| `bare_soil_OH` | None | OH soil backscatter |
| `snow_soil_DMRT` | None | Angular DMRT snow-soil boundary |
| `vegetation_soil_AIEM` | VART | OH direct soil term with AIEM angular boundary |
| `vegetation_snow_soil` | VART | Angular DMRT snow-soil boundary coupled to VART |

The polarization order is `VV`, `HH`, `VH`, `HV`.

## Outputs

The only public model output is the self-describing HDF5 file:

```text
veg_snow_soil_fGHz{fGHz}_inc_angle{inc_angle}.h5
```

No auxiliary CSV files or plot files are generated.

The HDF5 file contains the model variables and labels needed to interpret
them:

| HDF5 item | Definition |
| --- | --- |
| `/summary_numeric` | Numeric scenario results. Each row is one scenario case. |
| `/summary_numeric_columns` | Column labels for `/summary_numeric`. |
| `/summary_scenario` | Scenario label for each result row. |
| `/metadata_output_variable` | Selected output type; the default is `sigma`. |
| `/metadata_output_file` | HDF5 filename returned by the model. |
| `/metadata_model` | Model identifier and version. |
| `/metadata_schema` | HDF5 schema identifier. |

The columns in `/summary_numeric` are:

| Column group | Variables |
| --- | --- |
| Case inputs | `soil_moisture`, `snow_depth_cm`, `NA` |
| Linear backscatter | `VV_linear`, `HH_linear`, `VH_linear`, `HV_linear` |
| dB backscatter | `VV_dB`, `HH_dB`, `VH_dB`, `HV_dB` |
| Cache status | `boundary_cache_hit`, `vegetation_cache_hit_count` |
