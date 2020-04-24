<table class="relative-table" style="width: 69.6669%;">
  <colgroup>
    <col style="width: 19.5519%;"/>
    <col style="width: 23.1161%;"/>
    <col style="width: 57.332%;"/> </colgroup>
  <tbody>
    <tr>
      <td colspan="1">Variable</td>
      <td colspan="1">Name</td>
      <td colspan="1">Notes</td>
    </tr>
    <tr>
      <td colspan="1">ID</td>
      <td>VSIMPLE_INDEX_MASTER</td>
      <td colspan="1">
        <p>In-house encrypted ENHI</p>
      </td>
    </tr>
    <tr>
      <td colspan="1">Study index date</td>
      <td>view_visit_date</td>
      <td colspan="1">
        <p>Predict visit date in which eligibility criteria is met</p>
      </td>
    </tr>
    <tr>
      <td colspan="1">Predict visit sequence</td>
      <td>view_visit_seq</td>
      <td colspan="1">
        <p>The <em>n</em>th Predict visit that is captured by eligibility criteria</p>
      </td>
    </tr>
    <tr>
      <td colspan="1">Age</td>
      <td>view_ag_age</td>
      <td colspan="1">
        <p>Age in years, 25 - 74 only, as at study index date</p>
      </td>
    </tr>
    <tr>
      <td colspan="1">Date of birth</td>
      <td>view_ag_dob</td>
      <td colspan="1">
        <p>Cleaned date of birth from NHI and agreed with Predict</p>
      </td>
    </tr>
    <tr>
      <td colspan="1">Ethnicity</td>
      <td>
        <p>view_ag_eth</p>
        <p>
          <span>pt_en_sole_eth</span>
        </p>
        <p>
          <span>pt_en_solecombo_eth</span>
        </p>
      </td>
      <td colspan="1">
        <p>By default, `view_ag_eth` is used by VIEW as it adopts MoH's prioritisation protocol. For sensitivity analysis, could use `<span>pt_en_sole_eth` or `<span>pt_en_solecombo_eth` which classifies individuals by their sole </span>
          </span>ethnicity (or combination if applicable). These are regarded as more accurate representation of one's ethnicity as it does not alter an individual's response through prioritisation.</p>
        <ul>
          <li>1 = NZ European</li>
          <li>2 = Maori</li>
          <li>3 = Pacific</li>
          <li>4 = Other Asian</li>
          <li>42 = Chinese</li>
          <li>43 = Indian</li>
          <li>5 = MELAA</li>
          <li>9 = Other or unknown</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">Sex</td>
      <td>view_ag_sex</td>
      <td colspan="1">
        <ul>
          <li>1 = Male</li>
          <li>0 = Female</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">DHB</td>
      <td>view_en_dhbcatchment</td>
      <td colspan="1">
        <p>For linkage to TestSafe, DHB catchments outside of the Northern regions should be removed. Only the following codes should be retained:</p>
        <ul>
          <li>11 = Northland</li>
          <li>21 = Waitemata</li>
          <li>22 = Auckland</li>
          <li>23 = Countries Manukau</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">NZ deprivation</td>
      <td>view_en_nzdep</td>
      <td colspan="1">
        <p>Meshblock converted to area level deprivation using the NZDep Index relevant to year of study index date. Deciles aggregated to quintiles.</p>
        <ul>
          <li>1 = Least deprived</li>
          <li>5 = Most deprived</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">Date of death</td>
      <td>view_ag_dod</td>
      <td colspan="1">
        <p>Date of death included only during 5 year follow-up with end-of-study at 2018-12-31</p>
      </td>
    </tr>
    <tr>
      <td colspan="1">Body mass index</td>
      <td>pt_en_bmi</td>
      <td colspan="1">Significant enrichment undertaken. See Billy for details.</td>
    </tr>
    <tr>
      <td colspan="1">Diastolic blood pressure</td>
      <td>
        <p>pt_en_dbp</p>
        <p>
          <span>pt_en_dbp2</span>
        </p>
      </td>
      <td colspan="1">
        <p>VIEW takes the average of two sitting blood pressure values. Ensure field is a continuous numeric variable.</p>
        <ul>
          <li>Diastolic &lt;20 OR &gt;200</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">Blood glucose</td>
      <td>
        <p>pt_en_glucose</p>
        <p>
          <span>pt_en_glucosedate</span>
        </p>
      </td>
      <td colspan="1">
        <span>Could be improved through TestSafe linkage for a more recent record or to reduce missingness. </span>
      </td>
    </tr>
    <tr>
      <td colspan="1">HDL cholesterol</td>
      <td>
        <p>pt_en_hdl</p>
        <p>
          <span>pt_en_hdldate</span>
        </p>
      </td>
      <td colspan="1">
        <span>Could be improved through TestSafe linkage for a more recent record or to reduce missingness. </span>
      </td>
    </tr>
    <tr>
      <td colspan="1">LDL cholesterol</td>
      <td>
        <p>pt_en_ldl</p>
        <p>
          <span>pt_en_ldldate</span>
        </p>
      </td>
      <td colspan="1">
        <span>Could be improved through TestSafe linkage for a more recent record or to reduce missingness. </span>
      </td>
    </tr>
    <tr>
      <td colspan="1">Systolic blood pressure</td>
      <td>
        <p>
          <span>pt_en_sbp</span>
        </p>
        <p>
          <span>pt_en_sbp2</span>
        </p>
      </td>
      <td colspan="1">
        <p>VIEW takes the average of two sitting blood pressure values. Ensure field is a continuous numeric variable.</p>
        <ul>
          <li>Systolic &lt;40 OR &gt;310</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">Total HDL ratio</td>
      <td>
        <p>
          <span>pt_en_tchdl_ratio</span>
        </p>
        <p>
          <span>pt_en_tchdl_ratiodate</span>
        </p>
      </td>
      <td colspan="1">Total:HDL ratio recorded in Predict. Could be improved through TestSafe linkage for a more recent record or to reduce missingness.</td>
    </tr>
    <tr>
      <td colspan="1">Total cholesterol</td>
      <td>
        <p>
          <span>pt_en_tcl</span>
        </p>
        <p>
          <span>pt_en_tcldate</span>
        </p>
      </td>
      <td colspan="1">
        <span>Could be improved through TestSafe linkage for a more recent record or to reduce missingness. </span>
      </td>
    </tr>
    <tr>
      <td colspan="1">Family history of CVD</td>
      <td>pt_familyhistory</td>
      <td colspan="1">
        <ul>
          <li>1 = Yes</li>
          <li>0 = No</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">Genetic lipid disorder</td>
      <td>pt_gen_lipid</td>
      <td colspan="1">
        <ul>
          <li>1 = Yes</li>
          <li>0 = No</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <span>Metabolic syndrome</span>
      </td>
      <td>pt_metabolic_syndrome_derived</td>
      <td colspan="1">
        <p>Metabolic syndrome derived from the NCEP-ATPIII definition. The definition required patients to have 3 or more of five risk factors: abdominal obesity (waist circumference ≥ 100cm in men, 90cm in women), triglycerides level ≥ 1.7mmol/L, HDL ≤1.0mmol/L in men and ≤1.3mmol/L in women, BP ≥ 130/85mmHg and elevated fasting glucose (≥ 6.1 mmol/L).</p>
        <ul>
          <li>0 = No factors</li>
          <li>1 = One factor</li>
          <li>2 = Two factors</li>
          <li>3 = Three factors</li>
          <li>4 = Four factors</li>
          <li>5 = All five factors</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">Pure Framingham risk score</td>
      <td>pt_pure_framingham</td>
      <td colspan="1">Used as a reference</td>
    </tr>
    <tr>
      <td colspan="1">Renal disease status</td>
      <td>pt_renal</td>
      <td colspan="1">Should be non-existent in a diabetes-free cohort</td>
    </tr>
    <tr>
      <td colspan="1">
        <br/>
      </td>
      <td>pt_smoking</td>
      <td colspan="1">
        <p>Reclassification of smoking status is required in the analytical step. For example, three categories can be derived representing non-smoker, ex-smoker, and smoker.</p>
        <ul>
          <li>0 = Never</li>
          <li>1 = Quit &gt;12 months (aka. ex-smoker)</li>
          <li>2 = Quit &lt;=12 months (aka. ex-smoker)</li>
          <li>3 = Up to 10 / day (aka. smoker)</li>
          <li>4 = 11 - 19 / day (aka. smoker)</li>
          <li>5 = 20+ / day (aka. smoker)</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">Triglycerides</td>
      <td>
        <p>pt_tri</p>
        <p>
          <span>pt_tridate</span>
        </p>
      </td>
      <td colspan="1">
        <span>Could be improved through TestSafe linkage for a more recent record or to reduce missingness. </span>
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <p>History of gestational diabetes</p>
      </td>
      <td>hx_gest_diabetes</td>
      <td colspan="1">
        <p>NMDS diagnosis, any time prior to study index date. ICD 9 codes forward mapped to ICD10 v1 or v2. All diagnostic codes within:</p>
        <ul>
          <li>O2441</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">History of hepatitis C</td>
      <td>hx_hep_c</td>
      <td colspan="1">
        <p>
          <span>NMDS diagnosis, any time prior to study index date. ICD 9 codes forward mapped to ICD10 v1 or v2. All diagnostic codes within:</span>
        </p>
        <ul>
          <li>B182</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <p>History of hyperthyroidism</p>
      </td>
      <td>hx_hyperthyroid</td>
      <td colspan="1">
        <p>
          <span>NMDS diagnosis, any time prior to study index date. ICD 9 codes forward mapped to ICD10 v1 or v2. All diagnostic codes within:</span>
        </p>
        <ul>
          <li>E05</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <p>History of polycystic ovary syndrome</p>
      </td>
      <td>hx_polycys_ovary</td>
      <td colspan="1">
        <p>
          <span>NMDS diagnosis, any time prior to study index date. ICD 9 codes forward mapped to ICD10 v1 or v2. All diagnostic codes within:</span>
        </p>
        <ul>
          <li>E282</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <p>History of severe mental illness</p>
      </td>
      <td>hx_severe_mental_illness</td>
      <td colspan="1">
        <p>
          <span>PRIMHDS dataset - combines activity types and DSM diagnoses. Includes: schizophrenia, bipolar disorder, dementia, substance use disorder, depressive and anxiety disorders, developmental mental retardation, and other mental disorders. </span>
        </p>
      </td>
    </tr>
    <tr>
      <td colspan="1">Outcome of CVD (NMDS only)</td>
      <td>
        <p>out_broad_cvd</p>
        <p>
          <span>out_broad_cvd_adm_date</span>
        </p>
      </td>
      <td colspan="1">NMDS diagnosis involving VIEW's broad CVD definition during followup. <a href="https://wiki.auckland.ac.nz/pages/viewpage.action?pageId=153562344">See Wiki</a>. Flag is accompanied by date of first admission during follow up.</td>
    </tr>
    <tr>
      <td colspan="1">Outcome of diabetes (NMDS only)</td>
      <td>
        <p>
          <span>out_any_diabetes</span>
        </p>
        <p>
          <span>out_any_diabetes_adm_date</span>
        </p>
        <p>out_t2_diabetes</p>
        <p>out_t2_diabetes_adm_date</p>
      </td>
      <td colspan="1">
        <p>NMDS <span>diagnosis involving VIEW's</span> <ac:link>
            <ri:page ri:content-title="Diabetes Mellitus" ri:space-key="VIEW"/>
          </ac:link> definitions during followup. F<span>lag is accompanied by date of first admission during follow up.</span>
        </p>
        <ul>
          <li>
            <span>out_t2_diabetes = Type 2 diabetes diagnoses only. </span>
          </li>
          <li>
            <span>T2DM definitions lookup table in <a href="https://github.com/VIEW2020/DiabetesPrediction">Github repository here</a>.</span>
          </li>
          <li>
            <span>Last reviewed July 2017 by Sue Wells</span>
          </li>
          <li>
            <span>Used as component to improve diabetes outcome indicator</span>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <span>Outcome of diabetes (PREDICT only)</span>
      </td>
      <td>
        <p>sub_pt_diabetes23_post</p>
        <p>
          <span>sub_pt_diabetes23_post_date</span>
        </p>
      </td>
      <td colspan="1">
        <p>PREDICT indication for diabetes by GP - type 2 or unknown only. Evaluates any available PREDICT assessments during followup. Flag is accompanied by date of first PREDICT assessment in which diabetes type 2 or unknown are indicated.</p>
        <ul>
          <li>Used as component to improve diabetes outcome indicator</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <span>Outcome of diabetes (VDR only)</span>
      </td>
      <td>
        <p>vdr_out_diabetes</p>
        <p>
          <span>vdr_out_diabetes_date</span>
        </p>
      </td>
      <td colspan="1">
        <p>
          <span>VDR indication for diabetes by MoH during followup. Flag is accompanied by VDRs 'first identification date'.</span>
        </p>
        <ul>
          <li>Used as component to improve diabetes outcome indicator</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <p>Recent use of corticosteroids</p>
      </td>
      <td>ph_corticosteroid_prior_6mths</td>
      <td colspan="1">
        <span>Medication dispensing in PHARMS collection in prior 6 months of corticosteroids</span>
      </td>
    </tr>
    <tr>
      <td colspan="1">Recent use of NSAIDS</td>
      <td>ph_nonasp_nsaids_prior_6mths</td>
      <td colspan="1">
        <span>Medication dispensing in PHARMS collection in prior 6 months of </span>Non-aspirin, non-steroidal anti-inflammatory drugs in prior 6 months.</td>
    </tr>
    <tr>
      <td colspan="1">
        <span>Recent use of anti-psychotic medication</span>
      </td>
      <td colspan="1">
        <p>
          <span>ph_atypical_any_prior_6mths</span>
        </p>
        <p>
          <span>
            <span>ph_typical_any_prior_6mths</span>
          </span>
        </p>
        <p>
          <span>
            <span>ph_lithium_prior_6mths</span>
          </span>
        </p>
        <p>
          <span>
            <span>ph_navalproate_prior_6mths</span>
          </span>
        </p>
        <p>
          <span>
            <span>ph_clozapine_prior_6mths</span>
          </span>
        </p>
        <p>
          <span>
            <span>ph_olanzapine_any_prior_6mths</span>
            <br/>
          </span>
        </p>
      </td>
      <td colspan="1">
        <p>
          <span>Medication dispensing in PHARMS collection in prior 6 months. See </span>
          <ac:link>
            <ri:page ri:content-title="CVD Risk and Mental Illness" ri:space-key="VIEW"/>
          </ac:link>
          <span> for chemical groups.</span>
        </p>
        <ul>
          <li>
            <span>
              <span>ph_navalproate_prior_6mths = anti-seizure drugs</span>
              <br class="_mce_tagged_br"/>
            </span>
          </li>
          <li>Used as component to improve history of severe mental illness indicator<span>
              <span>
                <br/>
              </span>
            </span>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">Use of anti-diabetes medication in follow-up</td>
      <td>
        <p>ph_all_diabetes_post</p>
        <p>
          <span>ph_all_diabetes_post_date</span>
        </p>
        <p>
          <span>ph_insulin_post</span>
        </p>
        <p>
          <span>ph_insulin_post_date</span>
        </p>
        <p>
          <span>ph_metformin_post</span>
        </p>
        <p>
          <span>ph_metformin_post_date</span>
        </p>
        <p>
          <span>ph_other_oralhypos_post</span>
        </p>
        <p>
          <span>ph_other_oralhypos_post_date</span>
        </p>
      </td>
      <td colspan="1">
        <p>
          <span>Medication dispensing in PHARMS collection in prior 6 months. See <ac:link>
              <ri:page ri:content-title="VIEW Medication Definitions" ri:space-key="VIEW"/>
            </ac:link> </span>
          <span>for chemical groups.</span>
        </p>
        <ul>
          <li>Used as component to improve diabetes outcome indicator</li>
          <li>
            <span>`imp_out_t2_diabetes` uses Metfomin + other orals medications only</span>
          </li>
          <li>
            <span>
              <span>`imp_out_t2_diabetes_anymx` uses all anti-diabetes medication</span>
              <br/>
            </span>
          </li>
          <li>
            <span>
              <span>`<span>imp_out_any_diabetes</span>` uses all anti-diabetes medication</span>
            </span>
          </li>
          <li>
            <span>
              <span>`<span>imp_out_any_diabetes_vdr` uses all anti-diabetes medication</span>
              </span>
            </span>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">HbA1c at baseline</td>
      <td>
        <p>imp_hba1c_2y30d_result</p>
        <p>
          <span>imp_hba1c_2y30d_resultdate</span>
        </p>
      </td>
      <td colspan="1">HbA1c result nearest to study index date, within 2 years prior and 30 day post window. Improved using TestSafe and any available Predict records.</td>
    </tr>
    <tr>
      <td colspan="1">TCHDL at baseline</td>
      <td>
        <p>imp_tchdl_2yr30d_result</p>
        <p>
          <span>imp_tchdl_2yr30d_resultdate</span>
        </p>
      </td>
      <td colspan="1">
        <span>Total HDL ratio result <span>nearest to study index date, within 2 years prior and 30 day post window. Improved using TestSafe and any available Predict records. </span>
        </span>
      </td>
    </tr>
    <tr>
      <td colspan="1">eGFR at baseline</td>
      <td>
        <p>imp_egfr_2yr30d_result</p>
        <p>
          <span>imp_egfr_2yr30d_resultdate</span>
        </p>
      </td>
      <td colspan="1">
        <span>eGFR derived from serum creatinine nearest to study index date, within 2 years prior and 30 day post window. Improved using TestSafe and any available prior Predict records. Conversion from serum creatinine follows CKD-Epi study equation.</span>
      </td>
    </tr>
    <tr>
      <td colspan="1">ACR at baseline</td>
      <td>
        <p>imp_acr_2yr30d_result</p>
        <p>
          <span>imp_acr_2yr30d_resultdate</span>
        </p>
      </td>
      <td colspan="1">ACR <span>result </span>
        <span>nearest to study index date, within 2 years prior and 30 day post window. Improved using TestSafe and any available Predict records. </span>
      </td>
    </tr>
    <tr>
      <td colspan="1">ACR at baseline (extended)</td>
      <td>
        <p>imp_acr_2yr18m_result</p>
        <p>
          <span>imp_acr_2yr18m_resultdate</span>
        </p>
      </td>
      <td colspan="1">
        <span>ACR result </span>
        <span>nearest to study index date, within 2 years prior and 18 month post (extended) window. Improved using TestSafe and any available Predict records. </span>
      </td>
    </tr>
    <tr>
      <td colspan="1">Abnormal HbA1c during follow-up</td>
      <td>
        <p>imp_hba1c_post_50mm</p>
        <p>
          <span>imp_hba1c_post_50mmdate</span>
        </p>
      </td>
      <td colspan="1">First indication of abnormal HbA1c (&gt;=50 mmol/mol) during followup. <span>Flag is accompanied by date of first HbA1c result in which abnormal HbA1c is indicated.</span>
      </td>
    </tr>
    <tr>
      <td colspan="1">Improved outcome T2 Only</td>
      <td>
        <p>imp_out_t2_diabetes</p>
        <p>
          <span>imp_out_t2_diabetes_date</span>
        </p>
      </td>
      <td colspan="1">
        <ul>
          <li>Flag indicating type-II DM in diagnosed outcomes, OR</li>
          <li>Metformin and other oral glycaemic drugs in follow-up, OR</li>
          <li>Abnormal HbA1c (&gt;=50 mmol/mol) during followup;</li>
          <li>Accompanied by first date in which any of the above conditions were met.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">Improved outcome T2 with any DM medication</td>
      <td>
        <p>imp_out_t2_diabetes_anymx</p>
        <p>
          <span>imp_out_t2_diabetes_anymx_date</span>
        </p>
      </td>
      <td colspan="1">
        <ul>
          <li>
            <span>Flag indicating type-II DM in diagnosed outcomes, OR </span>
          </li>
          <li>
            <span>Any anti-diabetes drugs (inc. insulin) in follow-up, OR </span>
          </li>
          <li>
            <span>Abnormal HbA1c (&gt;=50 mmol/mol) during followup; </span>
          </li>
          <li>
            <span>Accompanied by first date in which any of the above conditions were met. </span>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">Improved outcome of any DM</td>
      <td>
        <p>imp_out_any_diabetes</p>
        <p>
          <span>imp_out_any_diabetes_date</span>
        </p>
      </td>
      <td colspan="1">
        <ul>
          <li>
            <span>Flag indicating any DM in diagnosed outcomes (all types), OR </span>
          </li>
          <li>
            <span>Any anti-diabetes drugs (inc. insulin) in follow-up, OR </span>
          </li>
          <li>
            <span>Abnormal HbA1c (&gt;=50 mmol/mol) during followup; </span>
          </li>
          <li>
            <span>Accompanied by first date in which any of the above conditions were met. </span>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">Improved outcome of any DM with VDR</td>
      <td>
        <p>imp_out_any_diabetes_vdr</p>
        <p>
          <span>imp_out_any_diabetes_vdr_date</span>
        </p>
      </td>
      <td colspan="1">
        <ul>
          <li>
            <span>Flag indicating any DM in diagnosed outcomes (all types), OR </span>
          </li>
          <li>
            <span>Any anti-diabetes drugs (inc. insulin) in follow-up, OR </span>
          </li>
          <li>
            <span>Abnormal HbA1c (&gt;=50 mmol/mol) during followup, OR </span>
          </li>
          <li>
            <span>First VDR indication during followup; </span>
          </li>
          <li>
            <span>accompanied by first date in which any of the above conditions were met. </span>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">Improved fatal CVD</td>
      <td>imp_fatal_cvd</td>
      <td colspan="1">
        <ul>
          <li>CVD cause of death recorded in Mortality Collection, OR</li>
          <li>During follow-up:<ul>
              <li>
                <a href="https://wiki.auckland.ac.nz/display/VIEW/VIEW+Disease+Definitions#VIEWDiseaseDefinitions-BroadCVD" rel="nofollow">Broad CVD</a> hospital admission within 28 days of death, OR</li>
              <li>
                <a href="https://wiki.auckland.ac.nz/display/VIEW/VIEW+Disease+Definitions#VIEWDiseaseDefinitions-CoronaryProcedures" rel="nofollow">PCI / CABG</a> procedure within 28 days of death, OR</li>
              <li>Peripheral vascular procedure within 28 days of death</li>
            </ul>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">Improved fatal diabetes</td>
      <td>imp_fatal_diabetes</td>
      <td colspan="1">
        <ul>
          <li>Diabetes cause of death recorded in Mortality Collection, OR</li>
          <li>During follow-up:<ul>
              <li>Diabetes hospital admission within 28 days of death</li>
            </ul>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <span>Improved history of atrial fibiration</span>
      </td>
      <td>imp_hx_af</td>
      <td colspan="1">
        <ul>
          <li>Atrial fibrillation in PREDICT, OR</li>
          <li>Any prior hospitalisation of <a href="https://wiki.auckland.ac.nz/display/VIEW/VIEW+Disease+Definitions#VIEWDiseaseDefinitions-AtrialFibrillation" rel="nofollow">atrial fibrillation</a>
          </li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <span>Improved history of CVD with improved history of heart failure</span>
      </td>
      <td>imp_hx_cvd_with_hf</td>
      <td colspan="1">
        <ul>
          <li>MI / IHD / PTCA / CABG / stroke / TIA / PVD in PREDICT, OR</li>
          <li>Any prior hospitalisation of <a href="https://wiki.auckland.ac.nz/display/VIEW/VIEW+Medication+Definitions#VIEWMedicationDefinitions-Antianginal" rel="nofollow">antianginal medication</a> (including stroke, TIA, cardiac, cerebral, and peripheral vascular procedures), OR</li>
          <li>Any prior hospitalisation of haemorrhagic stroke, OR</li>
          <li>Angina in PREDICT, OR</li>
          <li>Any prior hospitalisation for angina, OR</li>
          <li>Dispensing of at least one <a href="https://wiki.auckland.ac.nz/display/VIEW/VIEW+Medication+Definitions#VIEWMedicationDefinitions-Antianginal" rel="nofollow">antianginal medication</a> on at lease 3 occasions in the last 5 years (they dont need to be consecutive)</li>
          <li>Any prior hospitalisation for heart failure</li>
          <li>Dispensing of loop diuretics on at least 3 occasions in last 4 years OR Metolazone in last 6 months</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <span>Improved recent use of BP lowering medication</span>
      </td>
      <td>imp_hx_antihypertensives</td>
      <td colspan="1">ACEI / AT2 / beta-Blocker / Calcium channel blocker / thiazides / other antihypertensive drugs in PREDICT, OR<ul>
          <li>Dispensing of any <a href="https://wiki.auckland.ac.nz/display/VIEW/VIEW+Medication+Definitions#VIEWMedicationDefinitions-BloodPressureLowering" rel="nofollow">blood pressure lowering drug</a> in the last 6 months</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <span>Improved recent use of anti-thrombotics</span>
      </td>
      <td>imp_hx_antithrombotics</td>
      <td colspan="1">
        <ul>
          <li>Aspirin / Clopidogrel / Warfarin in PREDICT, OR</li>
          <li>Dispensing of any <a href="https://wiki.auckland.ac.nz/display/VIEW/VIEW+Medication+Definitions#VIEWMedicationDefinitions-Antiplatelet" rel="nofollow">antiplatelet drugs</a> in the last 6 months, OR</li>
          <li>DIspensing of any <a href="https://wiki.auckland.ac.nz/display/VIEW/VIEW+Medication+Definitions#VIEWMedicationDefinitions-Anticoagulant" rel="nofollow">anticoagulant drugs</a> in the last 6 months</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <span>Improved recent use of lipid lowering drugs</span>
      </td>
      <td>imp_hx_lipidlowering</td>
      <td colspan="1">
        <ul>
          <li>Statin / fibrate / other lipid drugs in PREDICT, OR</li>
          <li>Dispensing of any <a href="https://wiki.auckland.ac.nz/display/VIEW/VIEW+Medication+Definitions#VIEWMedicationDefinitions-LipidLowering" rel="nofollow">lipid lowering drugs</a> in the last 6 months</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <span>Improved history of COPD</span>
      </td>
      <td>imp_hx_copd</td>
      <td colspan="1">
        <ul>
          <li>
            <span>NMDS </span>
            <span>diagnosis containing prior admission of any codes within </span>J44</li>
          <li>Recent PHARMS dispensing of LAMA drugs in past 6 months</li>
          <li>
            <span>Recent PHARMS dispensing of </span>LAMA+LABA combination drugs in past 6 months</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <p>Improved history of asthma</p>
      </td>
      <td>imp_hx_asthma</td>
      <td colspan="1">
        <ul>
          <li>NMDS diagnosis containing prior admission of any codes within J45</li>
          <li>Recent PHARMS dispensing of LABA drugs in past 6 months</li>
          <li>Recent PHARMS dispensing of <span>LABA+ICS</span> combination drugs in past 6 months</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <span>Improved history of gout</span>
      </td>
      <td>imp_hx_gout</td>
      <td colspan="1">
        <ul>
          <li>NMDS diagnosis containing prior admission of any codes within M10</li>
          <li>Recent PHARMS dispensing of gout-specific drugs in past 6 months including Allopurinol, Febuxostat, Benzbromarone, and Colchicine</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <span>Improved history of cancer</span>
      </td>
      <td>imp_hx_cancer</td>
      <td colspan="1">
        <ul>
          <li>
            <span>NMDS diagnosis containing prior admission of any codes in s</span>tatus A cancer diagnoses</li>
          <li>Indication of cancer in national cancer registry prior to study index date</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <p>
          <span>Improved history of</span> rheumatoid arthritis</p>
      </td>
      <td>imp_hx_rheumatoid</td>
      <td colspan="1">
        <ul>
          <li>NMDS diagnosis containing prior admission of any codes within M06</li>
          <li>Recent PHARMS dispensing of gout-specific drugs in past 6 months including <span>Auranofin, Hydroxychloroquine, Leflunomide, and Penicillamine</span>
          </li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>