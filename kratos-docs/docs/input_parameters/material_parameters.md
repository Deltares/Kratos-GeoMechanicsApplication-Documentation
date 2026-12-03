# MaterialParameters.json file description

The material parameters json-file contains descriptions of several material models and their properties which can be adopted by a Kratos simulation. 
The user is responsible for providing a consistent set of material parameters.

By clicking on an annotation (1) the user is provided with more detailed information about a property.
{ .annotate }

1. Here more information about an annotation can be found.


The structural format of the MaterialParameters.json is as follows:

```json
{
  "properties": [ //(1)!
    {
      "model_part_name": "PorousDomain.Material_1", //(2)!
      "properties_id": 1, //(3)!
      "Material": { //(4)!
        "constitutive_law": { //(5)!
          "name": "GeoLinearElasticPlaneStrain2DLaw" //(6)!
        },
        "Variables": { } //(7)!
      }
    }
  ]
}
```

1. Start of the properties list.
2. Name of the model part to which this material will be assigned. Type: string.
3. Unique ID of this material. Type: integer.
4. Start of the material description.
5. Definition of the constitutive law.
6. Name of the soil constitutive law. Type: string. [Supported examples.](#supported-constitutive-laws)
7. Material properties relevant for the current constitutive law. [Details.](#variables)

When a project needs various materials, multiple items can be added to the properties list, each having its own unique ID and possibly varying constitutive laws and/or material properties.

## Supported constitutive laws
### Incremental linear elastic law for plane strain models

`GeoLinearElasticPlaneStrain2DLaw` is an incremental linear elastic constitutive law that is to be used by plane strain models only. By default it uses a constant `YOUNG_MODULUS`. A stress-dependent Schanz–Vermeer formulation for the Young's modulus can be selected in the variables section:

```json
{
    "GEO_YOUNGS_MODULUS_FORMULATION": "SCHANZ_VERMEER", //(1)!
    "YOUNG_MODULUS": 1.0e+07, //(2)!
    "POISSON_RATIO": 0.0, //(3)!
    "GEO_PRESSURE_REFERENCE": 50.0, //(4)!
    "GEO_STRESS_DEPENDENCY_EXPONENT": 1.0, //(5)!
    "GEO_COHESION": 1.0e+03, //(6)!
    "GEO_FRICTION_ANGLE": 20.0 //(7)!
}
```

1. `GEO_YOUNGS_MODULUS_FORMULATION` specifies the formulation for the Young's modulus. Type: string. Options: `"CONSTANT"` or `"SCHANZ_VERMEER"`.
2. {{ youngs_modulus }}
3. {{ poissons_ratio }}
4. `GEO_PRESSURE_REFERENCE` is the reference pressure for the stress-dependent modulus. Type: number.
5. `GEO_STRESS_DEPENDENCY_EXPONENT` is the exponent for the stress-dependent modulus. Type: number.
6. {{ geo_cohesion }}
7. {{ geo_friction_angle }}

`YOUNG_MODULUS` is the reference modulus, `GEO_PRESSURE_REFERENCE` is the reference pressure and `GEO_STRESS_DEPENDENCY_EXPONENT` is the stiffness exponent. The reference pressure, exponent, cohesion and friction angle shall be non-negative, zero is allowed. The modulus depends on the finalized minor principal effective stress. Use `"CONSTANT"` or omit `GEO_YOUNGS_MODULUS_FORMULATION` for constant stiffness. See the [upstream formulation](https://github.com/KratosMultiphysics/Kratos/blob/v10.4.4/applications/GeoMechanicsApplication/custom_constitutive/README.md#12-stress-dependent-youngs-modulus-formulation) for details.

### Mohr-Coulomb for plane strain models

`GeoMohrCoulombLawPlaneStrain` is a Mohr-Coulomb plastic constitutive law for plane strain models. The following material-specific input can be supplied in the variables section.

If tension cut-off is desired:
```json
{
    "GEO_COHESION": 3.0e+03, //(1)!
    "GEO_FRICTION_ANGLE": 22.5, //(2)!
    "GEO_DILATANCY_ANGLE": 0.0, //(3)!
    "GEO_ENABLE_TENSION_CUT_OFF": true, //(4)!
    "GEO_TENSILE_STRENGTH": 7.24263e+03 //(5)!
}
```

1. {{ geo_cohesion }}
2. {{ geo_friction_angle }}
3. {{ geo_dilatancy_angle }}
4. Enable the tension cut-off. Type: boolean.
5. {{ geo_tensile_strength }}

If tension cut-off is not desired, set `"GEO_ENABLE_TENSION_CUT_OFF": false` or omit it entirely. Example:
```json
{
    "GEO_COHESION": 3.0e+03, //(1)!
    "GEO_FRICTION_ANGLE": 22.5, //(2)!
    "GEO_DILATANCY_ANGLE": 0.0, //(3)!
    "GEO_ENABLE_TENSION_CUT_OFF": false //(4)!
}
```

1. {{ geo_cohesion }}
2. {{ geo_friction_angle }}
3. {{ geo_dilatancy_angle }}
4. Enable the tension cut-off. Type: boolean.

Setting `GEO_ENABLE_TENSION_CUT_OFF` to `false` disables the cut-off; omit `GEO_TENSILE_STRENGTH` in this case. When the flag is `true`, tensile strength is required. If the flag is omitted, the cut-off is enabled when tensile strength is supplied and disabled otherwise.

The former names `GeoMohrCoulombWithTensionCutOff2D`, `GeoMohrCoulombWithTensionCutOff3D` and `GeoInterfaceCoulombWithTensionCutOff` remain available as deprecated aliases for `GeoMohrCoulombLawPlaneStrain`, `GeoMohrCoulombLaw3D` and `GeoInterfaceCoulombLawPlaneStrain`, respectively.

For adaptive constitutive substepping, the Mohr-Coulomb and interface Coulomb laws accept `GEO_MAX_RELATIVE_OVERSHOOT` and `GEO_MAX_NUMBER_OF_SUB_STEPS` in the material variables. The overshoot is a fraction in $(0, 1]$; the maximum number of substeps is an integer of at least 1. Their defaults are 1.0 and 1, respectively (no substepping). For example, use `0.1` and `100`, respectively. See the [upstream CROW material example](https://github.com/KratosMultiphysics/Kratos/blob/v10.4.4/applications/GeoMechanicsApplication/tests/crow_validation/mohr_coulomb_clay-sand/MaterialParametersWithSubstepping.json).

### Piecewise-linear moment capacity for plane strain beams

`KratosMultiphysics.GeoMechanicsApplication.PiecewiseLinearMomentCapacityPlaneStrainConstitutiveLaw` describes a piecewise-linear moment-curvature backbone with linear axial and shear stiffness. It can be used with `LinearTimoshenkoBeamElement2D2N`, for example:

```json
{
    "YOUNG_MODULUS": 200.0, //(1)!
    "POISSON_RATIO": 0.3, //(2)!
    "THICKNESS": 0.1, //(3)!
    "THICKNESS_EFFECTIVE_Y": 0.1, //(4)!
    "GEO_PIECEWISE_LINEAR_MOMENT_LAW": [ //(5)!
        [0.008, 0.1],
        [0.04, 0.25],
        [0.08, 0.5]
    ]
}
```

1. {{ youngs_modulus }}
2. {{ poissons_ratio }}
3. `THICKNESS` is the thickness of the beam. Type: number.
4. `THICKNESS_EFFECTIVE_Y` is the effective thickness in the y-direction. Type: number.
5. `GEO_PIECEWISE_LINEAR_MOMENT_LAW` is the piecewise-linear moment-curvature law. Type: array of pairs.

Each pair is a curvature and bending moment. The law inserts the origin `(0, 0)`, so the first supplied curvature and moment must be non-zero. Curvatures must increase strictly and moments must be non-decreasing. The backbone is mirrored for negative curvature and remains constant beyond its last point. Optionally, a positive `GEO_UNLOADING_RELOADING_MODULUS` enables unloading and reloading; without it the response follows the backbone. For more details, see the [upstream documentation](https://github.com/KratosMultiphysics/Kratos/blob/v10.4.4/applications/GeoMechanicsApplication/custom_constitutive/README.md#3-piecewise-linear-momentcapacity-plane-strain-law).


### User-defined soil model (UDSM) for plane strain models

`SmallStrainUDSM2DPlaneStrainLaw` is a user-defined material model for plane strain models only. This model requires the following material specific input in the variables section:

```json
{
  "UDSM_NAME": "UDSM.dll", //(1)!
  "UDSM_NUMBER": 1, //(2)!
  "IS_FORTRAN_UDSM": true, //(3)!
  "UMAT_PARAMETERS": [ ], //(4)!
  "USE_HENCKY_STRAIN": false  //(5)!
}
```

1. Path to the UDSM file (`.dll`). For various commonly used soil models see [Details](#umat-parameters-format). Type: string.
2. Material model ID in the UDSM. Type: integer.
3. Set to `true` if the UDSM file was written in FORTRAN. Type: boolean.
4. The UMAT parameters. Type: array of values. For various commonly used soil models see [details.](#umat-parameters-format)
5. Toggle to use the Hencky strain measure (natural/logarithmic strain). Type: boolean. Note: this should be used together with `move_mesh_flag` [solver settings in ProjectParameters.json](project_parameters.md#solver-settings-block-structure-format) and have the same value.
5. Toggle to use the Hencky strain measure (natural/logarithmic strain). Type: boolean. Note: this should be used together with `move_mesh_flag` [solver settings in ProjectParameters.json](project_parameters.md#solver-settings-block-structure-format) and have the same value.


### UMAT parameters format

Here, the input parameters are described for some soil models that are commonly used within Deltares. See [Soil Models](../theory/soil_models.md) for more background about how to obtain and use them.

#### abc-Isotache natural strain: `abc64.dll`

For abc-Isotache natural strain soil model, `abc64.dll`, the following parameters are expected:

| Parameters | Description |
| --- | --- |
| `a` | modified natural swelling index |
| `b` | modified natural compression index |
| `c` | modified natural secondary compression constant |
| `t` | time = 1.0 |
| `OCR` | overconsolidation ratio |

#### Mohr-Coulomb model: `MohrCoulomb64.dll`

The Mohr-Coulomb model in `MohrCoulomb64.dll` expects the UMAT parameters to be an array with the following components:

| Nr. | Description |
| --- | --- |
| 1. | Young's modulus [Pa] | 
| 2. | Poisson's ratio [-] | 
| 3. | Cohesion [Pa] | 
| 4. | Friction angle [deg] | 
| 5. | Dilatancy angle [deg] |
| 6. | Tension cut-off stress [Pa] |
| 7. | Yield function selector [0: Matsuoka–Nakai Convex, 1: Mohr–Coulomb, 2: Drucker–Prager, 3: Matsuoka–Nakai] | 
| 8. | Undrained Poisson's ratio [-] |

#### Mohr-Coulomb model: `example64.dll`

The Mohr-Coulomb model in `example64.dll` expects the UMAT parameters to be an array with the following components:

| Nr. | Description |
| --- | --- |
| 1. | Shear modulus [Pa] | 
| 2. | Poisson's ratio [-] | 
| 3. | Cohesion [Pa] | 
| 4. | Friction angle [deg] | 
| 5. | Dilatancy angle [deg] |
| 6. | Tension cut-off stress [Pa] |


## Variables
For geomechanical materials, the "Variables" section consists of the following parts:

1. [Drainage type](#drainage-types)
2. [General material properties of the soil](#general-material-properties-of-the-soil).
3. A description of the groundwater flow. This includes the [permeability](#permeability) and a [retention law](#retention-laws).
4. K_0 procedure parameters. Only included if a horizontal stress state is initialised. [K_0](#horizontal-stress-state-initialization)

### Drainage types
The drainage type of your material is given by the parameter `GEO_DRAINAGE_TYPE`. 

At present, the GeoMechanicsApplication supports two drainage types:

1. **Fully coupled.** With corresponding: `"GEO_DRAINAGE_TYPE" = "FULLY_COUPLED"`. </br> When this type is selected, the simulation will solve for the displacement field as well as the pore water pressure field in a coupled manner. In other words, the displacement field affects the pore water pressure field and vice versa.
2. **Keeping the pore water pressure field constant.** With corresponding: `"GEO_DRAINAGE_TYPE" = "CONSTANT_PW_FIELD"` </br>
When this type is selected, the simulation will solve for the displacement  field only. The pore water pressure field is kept constant, i.e. the pore water pressure degrees of freedom remain unchanged. Only the effect of the pore water pressure field on the displacement field is taken into account for the coupling.


### General material properties of the soil

```json
{
    "YOUNG_MODULUS": 1.0E+05, //(1)!
    "POISSON_RATIO": 0.25, //(2)!
    "POROSITY": 0.45, //(3)!
    "DENSITY_SOLID": 1.83486e+03, //(4)!
    "DENSITY_WATER": 1.01937e+03, //(5)!
    "BULK_MODULUS_SOLID": 1.0e+10, //(6)!
    "BULK_MODULUS_FLUID": 2.2e+09 //(7)!
    
}
```

1. {{ youngs_modulus }}
2. {{ poissons_ratio }}
3. {{ porosity }}
4. {{ density_solid }}
5. {{ density_water }}
6. {{ bulk_modulus_solid }}
7. {{ bulk_modulus_fluid }}


### Horizontal stress state initialization

For the initialization of an in-situ stress field, the $K_0$ procedure derives the horizontal effective stresses from a field of vertical effective stresses. To distinguish between the vertical and horizontal stress fields, we need to know the direction of gravity. Furthermore, we need additional input that details how the horizontal stress field is calculated from the vertical one. This can be specified in one of several ways:

- Direct input of $K_{0}^{\mathrm{nc}}$ as described [here](#direct-specification-of-k_0mathrmnc).
- Derivation of the $K_{0}$ value from the friction angle as described [here](#derivation-of-k_0mathrmnc-from-the-friction-angle).
- Direct specification of directional $K_{0}$ values as described [here](#direct-specification-of-directional-k_0-coefficients).


#### Direct specification of $K_0^{\mathrm{nc}}$

```json
{
    "K0_MAIN_DIRECTION": 1, //(1)!
    "K0_NC": 0.62 //(2)!
}
```

1. {{ k0_main_direction }}
2. $K_{0}^{\mathrm{nc}}$: coefficient for normally consolidated soil. Type: float. Range: [0.0, ->).


#### Derivation of $K_0^{\mathrm{nc}}$ from the friction angle

The $K_0^{\mathrm{nc}}$ can be derived from the friction angle as follows:

$$K_0^{nc} = 1.0 - \sin \phi$$

```json
{
    "K0_MAIN_DIRECTION": 1, //(1)!
    "GEO_FRICTION_ANGLE": 30.0 //(2)!
}
```

1. {{ k0_main_direction }}
2. {{ geo_friction_angle }}


#### Direct specification of directional $K_0$ coefficients

```json
{
    "K0_MAIN_DIRECTION": 1, //(1)!
    "K0_VALUE_XX": 0.5, //(2)!
    "K0_VALUE_YY": 1.0, //(3)!
    "K0_VALUE_ZZ": 0.5 //(4)!
}
```

1. {{ k0_main_direction }}
2. {{ k0_value_xx }}
3. {{ k0_value_yy }}
4. {{ k0_value_zz }}


### Permeability

The permeability describes the groundwater flow in the pores.

```json
{
  "PERMEABILITY_XX": 7.0E-11, //(1)!
  "PERMEABILITY_YY": 7.0E-11, //(2)!
  "PERMEABILITY_XY": 0.0, //(3)!
  "PERMEABILITY_ZZ": 7.0E-11, //(4)!
  "PERMEABILITY_YZ": 0.0, //(5)!
  "PERMEABILITY_ZX": 0.0, //(6)!
  "DYNAMIC_VISCOSITY": 0.0013, //(7)!
  "PERMEABILITY_CHANGE_INVERSE_FACTOR": 0.0 //(8)!
}
```

1. {{ permeability_xx }}
2. {{ permeability_yy }}
3. {{ permeability_xy }}
4. {{ permeability_zz }}
5. {{ permeability_yz }}
6. {{ permeability_zx }}
7. {{ dynamic_viscosity }}
8. {{ permeability_change_inverse_factor }}


### Retention laws

A retention law determines the pressure-dependent relative conductivity and storage capacity. The GeoMechanicsApplication supports several ways to describe this behavior by supplying one of the following strings for the setting `"RETENTION_LAW"`:

- `"SaturatedLaw"`
- `"SaturatedBelowPhreaticLevelLaw"`
- `"VanGenuchtenLaw"`

See the [upstream retention law documentation](https://github.com/KratosMultiphysics/Kratos/blob/v10.4.4/applications/GeoMechanicsApplication/custom_retention/README.md) for the full equations.


#### Fully saturated

For a fully saturated retention law, the relative permeability is always equal to 1.0, and the storage capacity equals 0.0. The saturation always equals the specified value.

```json
{
    "RETENTION_LAW": "SaturatedLaw", //(1)!
    "SATURATED_SATURATION": 1.0 //(2)!
}
```
1. Selection of retention law. Type: string. Options: `"SaturatedLaw"`, `"SaturatedBelowPhreaticLevelLaw"` or `"VanGenuchtenLaw"`.
2. {{ saturated_saturation }}


#### Saturated below the phreatic level

Below the phreatic level, the pores are assumed to be fully saturated as for the case of a fully saturated retention law. Above the phreatic level, there remains some pore water content indicated by a residual saturation as well as a minimum relative permeability.

```json
{
    "RETENTION_LAW": "SaturatedBelowPhreaticLevelLaw",
    "SATURATED_SATURATION": 1.0, //(1)!
    "RESIDUAL_SATURATION": 0.1, //(2)!
    "MINIMUM_RELATIVE_PERMEABILITY": 1.0E-04 //(3)!
}
```

1. Selection of retention law. Type: string. Options: `"SaturatedLaw"`, `"SaturatedBelowPhreaticLevelLaw"` or `"VanGenuchtenLaw"`.
2. {{ saturated_saturation_with_minimum_value }}
3. {{ residual_saturation }}
4. {{ minimum_relative_permeability }}


#### Retention law according to Van Genuchten

This retention law adopts the formulation proposed by Van Genuchten.

```json
{
    "RETENTION_LAW": "VanGenuchtenLaw",
    "SATURATED_SATURATION": 1.0, //(1)!
    "RESIDUAL_SATURATION": 0.1, //(2)!
    "MINIMUM_RELATIVE_PERMEABILITY": 1.0E-04, //(3)!
    "VAN_GENUCHTEN_AIR_ENTRY_PRESSURE": 2.561, //(4)!
    "VAN_GENUCHTEN_GN": 1.377, //(5)!
    "VAN_GENUCHTEN_GL": 1.25 //(6)!
}
```

1. {{ saturated_saturation_with_minimum_value }}
2. {{ residual_saturation }}
3. {{ minimum_relative_permeability }}
4. Air entry pressure [Pa]. Type: float. Range: (0.0, ->).
5. Pore-size distribution parameter $n$. Type: float. Kratos checks that it is positive; use $n > 1$ for the relative permeability formulation.
6. Pore-connectivity parameter $l$. Type: float. It may also be negative.

Kratos uses positive fluid pressure for suction and non-positive pressure for the saturated branch. For suction $p > 0$, the effective saturation is

$$S_e = \left(1 + (p/p_b)^n\right)^{-m}, \qquad m = 1 - 1/n,$$

where $p_b$ is `VAN_GENUCHTEN_AIR_ENTRY_PRESSURE`. For $p \le 0$, $S_e = 1$. The degree of saturation is $S = S_r + (S_s-S_r)S_e$; relative permeability follows the Mualem–Van Genuchten formulation, bounded below by `MINIMUM_RELATIVE_PERMEABILITY`. The parameter $m$ is derived from $n$, not supplied independently. 