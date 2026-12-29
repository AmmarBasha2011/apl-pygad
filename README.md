Last updated: 2026-12-02

# مكتبة pygad للغة APL

الخوارزمية الجينية. كلمات عربية للغة APL تلف حزمة Python الحقيقية `pygad`.

## التثبيت

```
عمار مكتبة تحميل pygad
```

أو من داخل مشروعك:

```apl
استورد pygad
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `pygad`، فلازم تكون متسطبة:

```
pip install pygad
```

## الكلمات اللي بتضيفها

**217 عنصراً عربياً** (الدوال: 214، الثوابت: 3).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `بايجاد_بيجاد_GA` | `pygad.pygad.GA` | دالة |
| `بايجاد_بيجاد_GA_بوش_إلى_فيلفيك` | `pygad.pygad.GA.push_to_vilvik` | دالة |
| `بايجاد_بيجاد_GA_ساف` | `pygad.pygad.GA.save` | دالة |
| `بايجاد_بيجاد_حمّل` | `pygad.pygad.load` | دالة |
| `بايجاد_بينتشماركس_تسب_TSP` | `pygad.benchmarks.tsp.TSP` | دالة |
| `بايجاد_بينتشماركس_تسب_TSP_تاور_طول` | `pygad.benchmarks.tsp.TSP.tour_length` | دالة |
| `بايجاد_بينتشماركس_دتلز_DTLZ1` | `pygad.benchmarks.dtlz.DTLZ1` | دالة |
| `بايجاد_بينتشماركس_دتلز_DTLZ2` | `pygad.benchmarks.dtlz.DTLZ2` | دالة |
| `بايجاد_بينتشماركس_دتلز_DTLZ3` | `pygad.benchmarks.dtlz.DTLZ3` | دالة |
| `بايجاد_بينتشماركس_دتلز_DTLZ4` | `pygad.benchmarks.dtlz.DTLZ4` | دالة |
| `بايجاد_بينتشماركس_زدت_ZDT1` | `pygad.benchmarks.zdt.ZDT1` | دالة |
| `بايجاد_بينتشماركس_زدت_ZDT1_باريتو_فرونت` | `pygad.benchmarks.zdt.ZDT1.pareto_front` | دالة |
| `بايجاد_بينتشماركس_زدت_ZDT2` | `pygad.benchmarks.zdt.ZDT2` | دالة |
| `بايجاد_بينتشماركس_زدت_ZDT2_باريتو_فرونت` | `pygad.benchmarks.zdt.ZDT2.pareto_front` | دالة |
| `بايجاد_بينتشماركس_زدت_ZDT3` | `pygad.benchmarks.zdt.ZDT3` | دالة |
| `بايجاد_بينتشماركس_زدت_ZDT4` | `pygad.benchmarks.zdt.ZDT4` | دالة |
| `بايجاد_بينتشماركس_زدت_ZDT4_باريتو_فرونت` | `pygad.benchmarks.zdt.ZDT4.pareto_front` | دالة |
| `بايجاد_بينتشماركس_زدت_ZDT6` | `pygad.benchmarks.zdt.ZDT6` | دالة |
| `بايجاد_بينتشماركس_زدت_ZDT6_باريتو_فرونت` | `pygad.benchmarks.zdt.ZDT6.pareto_front` | دالة |
| `بايجاد_بينتشماركس_كلاسيك_اكلي` | `pygad.benchmarks.classic.Ackley` | دالة |
| `بايجاد_بينتشماركس_كلاسيك_جريوانك` | `pygad.benchmarks.classic.Griewank` | دالة |
| `بايجاد_بينتشماركس_كلاسيك_راستريجين` | `pygad.benchmarks.classic.Rastrigin` | دالة |
| `بايجاد_بينتشماركس_كلاسيك_روسينبروك` | `pygad.benchmarks.classic.Rosenbrock` | دالة |
| `بايجاد_بينتشماركس_كلاسيك_ستشويفيل` | `pygad.benchmarks.classic.Schwefel` | دالة |
| `بايجاد_بينتشماركس_كلاسيك_سفير` | `pygad.benchmarks.classic.Sphere` | دالة |
| `بايجاد_بينتشماركس_كلاسيك_هيميلبلاو` | `pygad.benchmarks.classic.Himmelblau` | دالة |
| `بايجاد_بينتشماركس_كنابساك_كنابساك` | `pygad.benchmarks.knapsack.Knapsack` | دالة |
| `بايجاد_جاكن_جاكن_GACNN` | `pygad.gacnn.gacnn.GACNN` | دالة |
| `بايجاد_جاكن_جاكن_GACNN_إنشاء_بوبولاتيون` | `pygad.gacnn.gacnn.GACNN.create_population` | دالة |
| `بايجاد_جاكن_جاكن_GACNN_حدّث_بوبولاتيون_ترينيد_ويغتس` | `pygad.gacnn.gacnn.GACNN.update_population_trained_weights` | دالة |
| `بايجاد_جاكن_جاكن_بوبولاتيون_اس_فيكتورس` | `pygad.gacnn.gacnn.population_as_vectors` | دالة |
| `بايجاد_جاكن_جاكن_بوبولاتيون_اس_ماتريسيس` | `pygad.gacnn.gacnn.population_as_matrices` | دالة |
| `بايجاد_جان_جان_GANN` | `pygad.gann.gann.GANN` | دالة |
| `بايجاد_جان_جان_GANN_إنشاء_بوبولاتيون` | `pygad.gann.gann.GANN.create_population` | دالة |
| `بايجاد_جان_جان_GANN_حدّث_بوبولاتيون_ترينيد_ويغتس` | `pygad.gann.gann.GANN.update_population_trained_weights` | دالة |
| `بايجاد_جان_جان_إنشاء_نيتورك` | `pygad.gann.gann.create_network` | دالة |
| `بايجاد_جان_جان_بوبولاتيون_اس_فيكتورس` | `pygad.gann.gann.population_as_vectors` | دالة |
| `بايجاد_جان_جان_بوبولاتيون_اس_ماتريسيس` | `pygad.gann.gann.population_as_matrices` | دالة |
| `بايجاد_جان_جان_فاليدات_نيتورك_باراميتيرس` | `pygad.gann.gann.validate_network_parameters` | دالة |
| `بايجاد_فيسواليز_بلوت_بلوت` | `pygad.visualize.plot.Plot` | دالة |
| `بايجاد_فيسواليز_بلوت_بلوت_بلوت_باريتو_فرونت_بكب` | `pygad.visualize.plot.Plot.plot_pareto_front_pcp` | دالة |
| `بايجاد_فيسواليز_بلوت_بلوت_بلوت_باريتو_فرونت_سكاتير_ماتريكس` | `pygad.visualize.plot.Plot.plot_pareto_front_scatter_matrix` | دالة |
| `بايجاد_فيسواليز_بلوت_بلوت_بلوت_باريتو_فرونت_كورف` | `pygad.visualize.plot.Plot.plot_pareto_front_curve` | دالة |
| `بايجاد_فيسواليز_بلوت_بلوت_بلوت_باريتو_فرونت_هيتماب` | `pygad.visualize.plot.Plot.plot_pareto_front_heatmap` | دالة |
| `بايجاد_فيسواليز_بلوت_بلوت_بلوت_باريتو_فرونت_يفولوتيون` | `pygad.visualize.plot.Plot.plot_pareto_front_evolution` | دالة |
| `بايجاد_فيسواليز_بلوت_بلوت_بلوت_بوبولاتيون_ديفيرسيتي` | `pygad.visualize.plot.Plot.plot_population_diversity` | دالة |
| `بايجاد_فيسواليز_بلوت_بلوت_بلوت_جديد_سولوتيون_معدل` | `pygad.visualize.plot.Plot.plot_new_solution_rate` | دالة |
| `بايجاد_فيسواليز_بلوت_بلوت_بلوت_جينيس` | `pygad.visualize.plot.Plot.plot_genes` | دالة |
| `بايجاد_فيسواليز_بلوت_بلوت_بلوت_فيتنيس` | `pygad.visualize.plot.Plot.plot_fitness` | دالة |
| `بايجاد_فيسواليز_بلوت_بلوت_بلوت_فيتنيس_باند` | `pygad.visualize.plot.Plot.plot_fitness_band` | دالة |
| `بايجاد_فيسواليز_بلوت_بلوت_بلوت_ليفيسيكل` | `pygad.visualize.plot.Plot.plot_lifecycle` | دالة |
| `بايجاد_فيسواليز_بلوت_بلوت_بلوت_نون_دوميناتيد_هيبيرفولوم` | `pygad.visualize.plot.Plot.plot_non_dominated_hypervolume` | دالة |
| `بايجاد_فيسواليز_بلوت_جلب_ماتبلوتليب` | `pygad.visualize.plot.get_matplotlib` | دالة |
| `بايجاد_كن_كن_أقصى_بولينج_2_D` | `pygad.cnn.cnn.MaxPooling2D` | دالة |
| `بايجاد_كن_كن_أقصى_بولينج_2_D_أقصى_بولينج` | `pygad.cnn.cnn.MaxPooling2D.max_pooling` | دالة |
| `بايجاد_كن_كن_حدّث_ليرس_ترينيد_ويغتس` | `pygad.cnn.cnn.update_layers_trained_weights` | دالة |
| `بايجاد_كن_كن_دينس` | `pygad.cnn.cnn.Dense` | دالة |
| `بايجاد_كن_كن_دينس_دينس_لير` | `pygad.cnn.cnn.Dense.dense_layer` | دالة |
| `بايجاد_كن_كن_ري_LU` | `pygad.cnn.cnn.ReLU` | دالة |
| `بايجاد_كن_كن_ري_LU_ريلو_لير` | `pygad.cnn.cnn.ReLU.relu_layer` | دالة |
| `بايجاد_كن_كن_سطّح` | `pygad.cnn.cnn.Flatten` | دالة |
| `بايجاد_كن_كن_سطّح_سطّح` | `pygad.cnn.cnn.Flatten.flatten` | دالة |
| `بايجاد_كن_كن_سيجمويد` | `pygad.cnn.cnn.Sigmoid` | دالة |
| `بايجاد_كن_كن_سيجمويد_سيجمويد_لير` | `pygad.cnn.cnn.Sigmoid.sigmoid_layer` | دالة |
| `بايجاد_كن_كن_كوستوم_لوجير` | `pygad.cnn.cnn.CustomLogger` | دالة |
| `بايجاد_كن_كن_كونف_2_D` | `pygad.cnn.cnn.Conv2D` | دالة |
| `بايجاد_كن_كن_كونف_2_D_كونف` | `pygad.cnn.cnn.Conv2D.conv` | دالة |
| `بايجاد_كن_كن_كونف_2_D_كونف_2` | `pygad.cnn.cnn.Conv2D.conv_` | دالة |
| `بايجاد_كن_كن_ليرس_ويغتس` | `pygad.cnn.cnn.layers_weights` | دالة |
| `بايجاد_كن_كن_ليرس_ويغتس_اس_فيكتور` | `pygad.cnn.cnn.layers_weights_as_vector` | دالة |
| `بايجاد_كن_كن_ليرس_ويغتس_اس_ماتريكس` | `pygad.cnn.cnn.layers_weights_as_matrix` | دالة |
| `بايجاد_كن_كن_متوسط_بولينج_2_D` | `pygad.cnn.cnn.AveragePooling2D` | دالة |
| `بايجاد_كن_كن_متوسط_بولينج_2_D_متوسط_بولينج` | `pygad.cnn.cnn.AveragePooling2D.average_pooling` | دالة |
| `بايجاد_كن_كن_موديل` | `pygad.cnn.cnn.Model` | دالة |
| `بايجاد_كن_كن_موديل_بريديكت` | `pygad.cnn.cnn.Model.predict` | دالة |
| `بايجاد_كن_كن_موديل_ترين` | `pygad.cnn.cnn.Model.train` | دالة |
| `بايجاد_كن_كن_موديل_جلب_ليرس` | `pygad.cnn.cnn.Model.get_layers` | دالة |
| `بايجاد_كن_كن_موديل_حدّث_ويغتس` | `pygad.cnn.cnn.Model.update_weights` | دالة |
| `بايجاد_كن_كن_موديل_سوماري` | `pygad.cnn.cnn.Model.summary` | دالة |
| `بايجاد_كن_كن_موديل_فيد_عينة` | `pygad.cnn.cnn.Model.feed_sample` | دالة |
| `بايجاد_كن_كن_ينبوت_2_D` | `pygad.cnn.cnn.Input2D` | دالة |
| `بايجاد_ن_ن_إلى_اري` | `pygad.nn.nn.to_array` | دالة |
| `بايجاد_ن_ن_إلى_فيكتور` | `pygad.nn.nn.to_vector` | دالة |
| `بايجاد_ن_ن_بريديكت` | `pygad.nn.nn.predict` | دالة |
| `بايجاد_ن_ن_ترين` | `pygad.nn.nn.train` | دالة |
| `بايجاد_ن_ن_حدّث_ليرس_ترينيد_ويغتس` | `pygad.nn.nn.update_layers_trained_weights` | دالة |
| `بايجاد_ن_ن_حدّث_ويغتس` | `pygad.nn.nn.update_weights` | دالة |
| `بايجاد_ن_ن_دينس_لير` | `pygad.nn.nn.DenseLayer` | دالة |
| `بايجاد_ن_ن_ليرس_اكتيفاتيونس` | `pygad.nn.nn.layers_activations` | دالة |
| `بايجاد_ن_ن_ليرس_ويغتس` | `pygad.nn.nn.layers_weights` | دالة |
| `بايجاد_ن_ن_ليرس_ويغتس_اس_فيكتور` | `pygad.nn.nn.layers_weights_as_vector` | دالة |
| `بايجاد_ن_ن_ليرس_ويغتس_اس_ماتريكس` | `pygad.nn.nn.layers_weights_as_matrix` | دالة |
| `بايجاد_ن_ن_ينبوت_لير` | `pygad.nn.nn.InputLayer` | دالة |
| `بايجاد_هيلبير_اكتيفاتيونس_ريلو` | `pygad.helper.activations.relu` | دالة |
| `بايجاد_هيلبير_اكتيفاتيونس_سوفتماكس` | `pygad.helper.activations.softmax` | دالة |
| `بايجاد_هيلبير_اكتيفاتيونس_سيجمويد` | `pygad.helper.activations.sigmoid` | دالة |
| `بايجاد_هيلبير_فريد_فريد` | `pygad.helper.unique.Unique` | دالة |
| `بايجاد_هيلبير_فريد_فريد_جد_تو_دوبليكاتيس` | `pygad.helper.unique.Unique.find_two_duplicates` | دالة |
| `بايجاد_هيلبير_فريد_فريد_جلب_دوبليكات_جين_ينديسيس` | `pygad.helper.unique.Unique.get_duplicate_gene_indices` | دالة |
| `بايجاد_هيلبير_فريد_فريد_سولف_دوبليكات_جينيس` | `pygad.helper.unique.Unique.solve_duplicate_genes` | دالة |
| `بايجاد_هيلبير_فريد_فريد_سولف_دوبليكات_جينيس_حسب_سباك` | `pygad.helper.unique.Unique.solve_duplicate_genes_by_space` | دالة |
| `بايجاد_هيلبير_فريد_فريد_سولف_دوبليكات_جينيس_راندوملي` | `pygad.helper.unique.Unique.solve_duplicate_genes_randomly` | دالة |
| `بايجاد_هيلبير_فريد_فريد_سولف_دوبليكات_جينيس_ين_بوبولاتيون` | `pygad.helper.unique.Unique.solve_duplicate_genes_in_population` | دالة |
| `بايجاد_هيلبير_فريد_فريد_سولف_دوبليكاتيس_ديبلي` | `pygad.helper.unique.Unique.solve_duplicates_deeply` | دالة |
| `بايجاد_هيلبير_فريد_فريد_سولوتيون_ساتيسفيس_جين_كونسترينتس` | `pygad.helper.unique.Unique.solution_satisfies_gene_constraints` | دالة |
| `بايجاد_هيلبير_فريد_فريد_سيليكت_فريد_قيمة` | `pygad.helper.unique.Unique.select_unique_value` | دالة |
| `بايجاد_هيلبير_فريد_فريد_فريد_جين_حسب_سباك` | `pygad.helper.unique.Unique.unique_gene_by_space` | دالة |
| `بايجاد_هيلبير_فريد_فريد_فريد_جينيس_حسب_سباك` | `pygad.helper.unique.Unique.unique_genes_by_space` | دالة |
| `بايجاد_هيلبير_فريد_فريد_فريد_صحيح_جين_فروم_مدى` | `pygad.helper.unique.Unique.unique_int_gene_from_range` | دالة |
| `بايجاد_هيلبير_فريد_فريد_فريد_عشري_جين_فروم_مدى` | `pygad.helper.unique.Unique.unique_float_gene_from_range` | دالة |
| `بايجاد_هيلبير_فريد_فريد_ونباك_جين_سباك` | `pygad.helper.unique.Unique.unpack_gene_space` | دالة |
| `بايجاد_هيلبير_ميسك_هيلبير` | `pygad.helper.misc.Helper` | دالة |
| `بايجاد_هيلبير_ميسك_هيلبير_بريبار_باونديد_وبيراتور_سولوتيون` | `pygad.helper.misc.Helper.prepare_bounded_operator_solution` | دالة |
| `بايجاد_هيلبير_ميسك_هيلبير_بريبار_تشانجيد_وبيراتور_سولوتيون` | `pygad.helper.misc.Helper.prepare_changed_operator_solution` | دالة |
| `بايجاد_هيلبير_ميسك_هيلبير_بيك_وثير_كاتيجوريكال_قيمة` | `pygad.helper.misc.Helper.pick_other_categorical_value` | دالة |
| `بايجاد_هيلبير_ميسك_هيلبير_تشانج_بوبولاتيون_دتيب_اند_راوند` | `pygad.helper.misc.Helper.change_population_dtype_and_round` | دالة |
| `بايجاد_هيلبير_ميسك_هيلبير_تشانج_جين_دتيب_اند_راوند` | `pygad.helper.misc.Helper.change_gene_dtype_and_round` | دالة |
| `بايجاد_هيلبير_ميسك_هيلبير_جلب_باونديد_وبيراتور_جين_مدى` | `pygad.helper.misc.Helper.get_bounded_operator_gene_range` | دالة |
| `بايجاد_هيلبير_ميسك_هيلبير_جلب_جين_دتيب` | `pygad.helper.misc.Helper.get_gene_dtype` | دالة |
| `بايجاد_هيلبير_ميسك_هيلبير_جلب_جين_سباك_قيم` | `pygad.helper.misc.Helper.get_gene_space_values` | دالة |
| `بايجاد_هيلبير_ميسك_هيلبير_جلب_عشوائي_موتاتيون_مدى` | `pygad.helper.misc.Helper.get_random_mutation_range` | دالة |
| `بايجاد_هيلبير_ميسك_هيلبير_جلب_فاليد_جين_كونسترينت_قيم` | `pygad.helper.misc.Helper.get_valid_gene_constraint_values` | دالة |
| `بايجاد_هيلبير_ميسك_هيلبير_جلب_ينيتيال_بوبولاتيون_جين_كانديداتيس` | `pygad.helper.misc.Helper.get_initial_population_gene_candidates` | دالة |
| `بايجاد_هيلبير_ميسك_هيلبير_جلب_ينيتيال_بوبولاتيون_مدى` | `pygad.helper.misc.Helper.get_initial_population_range` | دالة |
| `بايجاد_هيلبير_ميسك_هيلبير_جينيرات_جين_قيمة` | `pygad.helper.misc.Helper.generate_gene_value` | دالة |
| `بايجاد_هيلبير_ميسك_هيلبير_جينيرات_جين_قيمة_راندوملي` | `pygad.helper.misc.Helper.generate_gene_value_randomly` | دالة |
| `بايجاد_هيلبير_ميسك_هيلبير_جينيرات_جين_قيمة_فروم_سباك` | `pygad.helper.misc.Helper.generate_gene_value_from_space` | دالة |
| `بايجاد_هيلبير_ميسك_هيلبير_سوماري` | `pygad.helper.misc.Helper.summary` | دالة |
| `بايجاد_هيلبير_ميسك_هيلبير_صفّي_جين_قيم_حسب_كونسترينت` | `pygad.helper.misc.Helper.filter_gene_values_by_constraint` | دالة |
| `بايجاد_هيلبير_ميسك_هيلبير_عينة_ينيتيال_بوبولاتيون_جين_قيم` | `pygad.helper.misc.Helper.sample_initial_population_gene_values` | دالة |
| `بايجاد_هيلبير_ميسك_هيلبير_فاليدات_جين_كونسترينت_كالابل_اوتبوت` | `pygad.helper.misc.Helper.validate_gene_constraint_callable_output` | دالة |
| `بايجاد_هيلبير_ميسك_هيلبير_كونفيرت_باونديد_وبيراتور_جين_قيمة` | `pygad.helper.misc.Helper.convert_bounded_operator_gene_value` | دالة |
| `بايجاد_هيلبير_ميسك_هيلبير_موتاتيون_تشانج_جين_دتيب_اند_راوند` | `pygad.helper.misc.Helper.mutation_change_gene_dtype_and_round` | دالة |
| `بايجاد_هيلبير_ميسك_هيلبير_هل_باونديد_وبيراتور_جين_قيمة_ين_سباك` | `pygad.helper.misc.Helper.is_bounded_operator_gene_value_in_space` | دالة |
| `بايجاد_هيلبير_ميسك_هيلبير_هل_جين_قيمة_ين_سباك` | `pygad.helper.misc.Helper.is_gene_value_in_space` | دالة |
| `بايجاد_هيلبير_ميسك_هيلبير_هل_كاتيجوريكال_جين` | `pygad.helper.misc.Helper.is_categorical_gene` | دالة |
| `بايجاد_هيلبير_ميسك_هيلبير_ينيتياليز_بارينتس_اري` | `pygad.helper.misc.Helper.initialize_parents_array` | دالة |
| `بايجاد_وتيلس_باراليل_فيتنيس_يفالواتيون` | `pygad.utils.parallel.FitnessEvaluation` | دالة |
| `بايجاد_وتيلس_بارينت_سيليكتيون_بارينت_سيليكتيون` | `pygad.utils.parent_selection.ParentSelection` | دالة |
| `بايجاد_وتيلس_بارينت_سيليكتيون_بارينت_سيليكتيون_تاورنامينت_سيليكتيون` | `pygad.utils.parent_selection.ParentSelection.tournament_selection` | دالة |
| `بايجاد_وتيلس_بارينت_سيليكتيون_بارينت_سيليكتيون_تاورنامينت_سيليكتيون_نسجا_2` | `pygad.utils.parent_selection.ParentSelection.tournament_selection_nsga2` | دالة |
| `بايجاد_وتيلس_بارينت_سيليكتيون_بارينت_سيليكتيون_تاورنامينت_سيليكتيون_نسجا_3` | `pygad.utils.parent_selection.ParentSelection.tournament_selection_nsga3` | دالة |
| `بايجاد_وتيلس_بارينت_سيليكتيون_بارينت_سيليكتيون_رانك_سيليكتيون` | `pygad.utils.parent_selection.ParentSelection.rank_selection` | دالة |
| `بايجاد_وتيلس_بارينت_سيليكتيون_بارينت_سيليكتيون_راوليت_وهيل_سيليكتيون` | `pygad.utils.parent_selection.ParentSelection.roulette_wheel_selection` | دالة |
| `بايجاد_وتيلس_بارينت_سيليكتيون_بارينت_سيليكتيون_ستوتشاستيك_ونيفيرسال_سيليكتيون` | `pygad.utils.parent_selection.ParentSelection.stochastic_universal_selection` | دالة |
| `بايجاد_وتيلس_بارينت_سيليكتيون_بارينت_سيليكتيون_ستيدي_حالة_سيليكتيون` | `pygad.utils.parent_selection.ParentSelection.steady_state_selection` | دالة |
| `بايجاد_وتيلس_بارينت_سيليكتيون_بارينت_سيليكتيون_عشوائي_سيليكتيون` | `pygad.utils.parent_selection.ParentSelection.random_selection` | دالة |
| `بايجاد_وتيلس_بارينت_سيليكتيون_بارينت_سيليكتيون_فيتنيس_سيليكتيون_بروبابيليتيس` | `pygad.utils.parent_selection.ParentSelection.fitness_selection_probabilities` | دالة |
| `بايجاد_وتيلس_بارينت_سيليكتيون_بارينت_سيليكتيون_نسجا_2_سيليكتيون` | `pygad.utils.parent_selection.ParentSelection.nsga2_selection` | دالة |
| `بايجاد_وتيلس_بارينت_سيليكتيون_بارينت_سيليكتيون_نسجا_3_سيليكتيون` | `pygad.utils.parent_selection.ParentSelection.nsga3_selection` | دالة |
| `بايجاد_وتيلس_بارينت_سيليكتيون_بارينت_سيليكتيون_وهيل_كومولاتيف_بروبس` | `pygad.utils.parent_selection.ParentSelection.wheel_cumulative_probs` | دالة |
| `بايجاد_وتيلس_ريبورت_ريبورت` | `pygad.utils.report.Report` | دالة |
| `بايجاد_وتيلس_ريبورت_ريبورت_جينيرات_ريبورت` | `pygad.utils.report.Report.generate_report` | دالة |
| `بايجاد_وتيلس_فاليداتيون_فاليداتيون` | `pygad.utils.validation.Validation` | دالة |
| `بايجاد_وتيلس_فاليداتيون_فاليداتيون_فاليدات_باراميتيرس` | `pygad.utils.validation.Validation.validate_parameters` | دالة |
| `بايجاد_وتيلس_فاليداتيون_فاليداتيون_فاليدات_مولتي_إيقاف_كريتيريا` | `pygad.utils.validation.Validation.validate_multi_stop_criteria` | دالة |
| `بايجاد_وتيلس_كروسوفير_كروسوفير` | `pygad.utils.crossover.Crossover` | دالة |
| `بايجاد_وتيلس_كروسوفير_كروسوفير_تو_بوينتس_كروسوفير` | `pygad.utils.crossover.Crossover.two_points_crossover` | دالة |
| `بايجاد_وتيلس_كروسوفير_كروسوفير_سبكس_كروسوفير` | `pygad.utils.crossover.Crossover.sbx_crossover` | دالة |
| `بايجاد_وتيلس_كروسوفير_كروسوفير_سكاتيريد_كروسوفير` | `pygad.utils.crossover.Crossover.scattered_crossover` | دالة |
| `بايجاد_وتيلس_كروسوفير_كروسوفير_سينجل_بوينت_كروسوفير` | `pygad.utils.crossover.Crossover.single_point_crossover` | دالة |
| `بايجاد_وتيلس_كروسوفير_كروسوفير_ونيفورم_كروسوفير` | `pygad.utils.crossover.Crossover.uniform_crossover` | دالة |
| `بايجاد_وتيلس_كواليتي_ينديكاتورس_جينيراتيونال_ديستانك` | `pygad.utils.quality_indicators.generational_distance` | دالة |
| `بايجاد_وتيلس_كواليتي_ينديكاتورس_سباسينج` | `pygad.utils.quality_indicators.spacing` | دالة |
| `بايجاد_وتيلس_كواليتي_ينديكاتورس_هيبيرفولوم` | `pygad.utils.quality_indicators.hypervolume` | دالة |
| `بايجاد_وتيلس_كواليتي_ينديكاتورس_ينفيرتيد_جينيراتيونال_ديستانك` | `pygad.utils.quality_indicators.inverted_generational_distance` | دالة |
| `بايجاد_وتيلس_موتاتيون_موتاتيون` | `pygad.utils.mutation.Mutation` | دالة |
| `بايجاد_وتيلس_موتاتيون_موتاتيون_ادابتيف_موتاتيون` | `pygad.utils.mutation.Mutation.adaptive_mutation` | دالة |
| `بايجاد_وتيلس_موتاتيون_موتاتيون_ادابتيف_موتاتيون_بروبس_حسب_سباك` | `pygad.utils.mutation.Mutation.adaptive_mutation_probs_by_space` | دالة |
| `بايجاد_وتيلس_موتاتيون_موتاتيون_ادابتيف_موتاتيون_بروبس_راندوملي` | `pygad.utils.mutation.Mutation.adaptive_mutation_probs_randomly` | دالة |
| `بايجاد_وتيلس_موتاتيون_موتاتيون_ادابتيف_موتاتيون_بوبولاتيون_فيتنيس` | `pygad.utils.mutation.Mutation.adaptive_mutation_population_fitness` | دالة |
| `بايجاد_وتيلس_موتاتيون_موتاتيون_ادابتيف_موتاتيون_حسب_سباك` | `pygad.utils.mutation.Mutation.adaptive_mutation_by_space` | دالة |
| `بايجاد_وتيلس_موتاتيون_موتاتيون_ادابتيف_موتاتيون_راندوملي` | `pygad.utils.mutation.Mutation.adaptive_mutation_randomly` | دالة |
| `بايجاد_وتيلس_موتاتيون_موتاتيون_سكرامبل_موتاتيون` | `pygad.utils.mutation.Mutation.scramble_mutation` | دالة |
| `بايجاد_وتيلس_موتاتيون_موتاتيون_سواب_جين_حسب_سباك` | `pygad.utils.mutation.Mutation.swap_gene_by_space` | دالة |
| `بايجاد_وتيلس_موتاتيون_موتاتيون_سواب_موتاتيون` | `pygad.utils.mutation.Mutation.swap_mutation` | دالة |
| `بايجاد_وتيلس_موتاتيون_موتاتيون_سيليكت_موتاتيون_جين_ينديسيس` | `pygad.utils.mutation.Mutation.select_mutation_gene_indices` | دالة |
| `بايجاد_وتيلس_موتاتيون_موتاتيون_عشوائي_موتاتيون` | `pygad.utils.mutation.Mutation.random_mutation` | دالة |
| `بايجاد_وتيلس_موتاتيون_موتاتيون_كثير_حدود_موتاتيون` | `pygad.utils.mutation.Mutation.polynomial_mutation` | دالة |
| `بايجاد_وتيلس_موتاتيون_موتاتيون_موتاتيون_بروبس_حسب_سباك` | `pygad.utils.mutation.Mutation.mutation_probs_by_space` | دالة |
| `بايجاد_وتيلس_موتاتيون_موتاتيون_موتاتيون_بروبس_راندوملي` | `pygad.utils.mutation.Mutation.mutation_probs_randomly` | دالة |
| `بايجاد_وتيلس_موتاتيون_موتاتيون_موتاتيون_بروسيس_جين_قيمة` | `pygad.utils.mutation.Mutation.mutation_process_gene_value` | دالة |
| `بايجاد_وتيلس_موتاتيون_موتاتيون_موتاتيون_حسب_سباك` | `pygad.utils.mutation.Mutation.mutation_by_space` | دالة |
| `بايجاد_وتيلس_موتاتيون_موتاتيون_موتاتيون_راندوملي` | `pygad.utils.mutation.Mutation.mutation_randomly` | دالة |
| `بايجاد_وتيلس_موتاتيون_موتاتيون_ينفيرسيون_موتاتيون` | `pygad.utils.mutation.Mutation.inversion_mutation` | دالة |
| `بايجاد_وتيلس_نسجا_2_NSGA2` | `pygad.utils.nsga2.NSGA2` | دالة |
| `بايجاد_وتيلس_نسجا_2_NSGA2_رتّب_سولوتيونس_نسجا_2` | `pygad.utils.nsga2.NSGA2.sort_solutions_nsga2` | دالة |
| `بايجاد_وتيلس_نسجا_2_NSGA2_كرودينج_ديستانك` | `pygad.utils.nsga2.NSGA2.crowding_distance` | دالة |
| `بايجاد_وتيلس_نسجا_3_NSGA3` | `pygad.utils.nsga3.NSGA3` | دالة |
| `بايجاد_وتيلس_نسجا_3_NSGA3_نسجا_3_اسوسيات_إلى_ريفيرينك_بوينتس` | `pygad.utils.nsga3.NSGA3.nsga3_associate_to_reference_points` | دالة |
| `بايجاد_وتيلس_نسجا_3_NSGA3_نسجا_3_جد_يكستريم_بوينتس` | `pygad.utils.nsga3.NSGA3.nsga3_find_extreme_points` | دالة |
| `بايجاد_وتيلس_نسجا_3_NSGA3_نسجا_3_جينيرات_ريفيرينك_بوينتس` | `pygad.utils.nsga3.NSGA3.nsga3_generate_reference_points` | دالة |
| `بايجاد_وتيلس_نسجا_3_NSGA3_نسجا_3_كومبوت_يديل_بوينت` | `pygad.utils.nsga3.NSGA3.nsga3_compute_ideal_point` | دالة |
| `بايجاد_وتيلس_نسجا_3_NSGA3_نسجا_3_كومبوت_ينتيرسيبتس` | `pygad.utils.nsga3.NSGA3.nsga3_compute_intercepts` | دالة |
| `بايجاد_وتيلس_نسجا_3_NSGA3_نسجا_3_نورماليز_فيتنيس` | `pygad.utils.nsga3.NSGA3.nsga3_normalize_fitness` | دالة |
| `بايجاد_وتيلس_نسجا_3_NSGA3_نسجا_3_نيتشينج_سيليكت` | `pygad.utils.nsga3.NSGA3.nsga3_niching_select` | دالة |
| `بايجاد_وتيلس_نسجا_NSGA` | `pygad.utils.nsga.NSGA` | دالة |
| `بايجاد_وتيلس_نسجا_NSGA_جلب_نون_دوميناتيد_ضبط` | `pygad.utils.nsga.NSGA.get_non_dominated_set` | دالة |
| `بايجاد_وتيلس_نسجا_NSGA_نون_دوميناتيد_سورتينج` | `pygad.utils.nsga.NSGA.non_dominated_sorting` | دالة |
| `بايجاد_وتيلس_ينجين_GA_ينجين` | `pygad.utils.engine.GAEngine` | دالة |
| `بايجاد_وتيلس_ينجين_GA_ينجين_ابلي_ينيتيال_بوبولاتيون_جين_كونسترينتس` | `pygad.utils.engine.GAEngine.apply_initial_population_gene_constraints` | دالة |
| `بايجاد_وتيلس_ينجين_GA_ينجين_بريبار_وبيراتور_اوتبوت` | `pygad.utils.engine.GAEngine.prepare_operator_output` | دالة |
| `بايجاد_وتيلس_ينجين_GA_ينجين_بريبار_ينيتيال_بوبولاتيون` | `pygad.utils.engine.GAEngine.prepare_initial_population` | دالة |
| `بايجاد_وتيلس_ينجين_GA_ينجين_بيست_سولوتيون` | `pygad.utils.engine.GAEngine.best_solution` | دالة |
| `بايجاد_وتيلس_ينجين_GA_ينجين_جينيرات_ينيتيال_بوبولاتيون` | `pygad.utils.engine.GAEngine.generate_initial_population` | دالة |
| `بايجاد_وتيلس_ينجين_GA_ينجين_راوند_جينيس` | `pygad.utils.engine.GAEngine.round_genes` | دالة |
| `بايجاد_وتيلس_ينجين_GA_ينجين_شغّل` | `pygad.utils.engine.GAEngine.run` | دالة |
| `بايجاد_وتيلس_ينجين_GA_ينجين_شغّل_حدّث_بوبولاتيون` | `pygad.utils.engine.GAEngine.run_update_population` | دالة |
| `بايجاد_وتيلس_ينجين_GA_ينجين_شغّل_سيليكت_بارينتس` | `pygad.utils.engine.GAEngine.run_select_parents` | دالة |
| `بايجاد_وتيلس_ينجين_GA_ينجين_شغّل_كروسوفير` | `pygad.utils.engine.GAEngine.run_crossover` | دالة |
| `بايجاد_وتيلس_ينجين_GA_ينجين_شغّل_لوب_رأس` | `pygad.utils.engine.GAEngine.run_loop_head` | دالة |
| `بايجاد_وتيلس_ينجين_GA_ينجين_شغّل_موتاتيون` | `pygad.utils.engine.GAEngine.run_mutation` | دالة |
| `بايجاد_وتيلس_ينجين_GA_ينجين_كال_اسحب_فيتنيس` | `pygad.utils.engine.GAEngine.cal_pop_fitness` | دالة |
| `بايجاد_وتيلس_ينجين_GA_ينجين_ينيتياليز_بوبولاتيون` | `pygad.utils.engine.GAEngine.initialize_population` | دالة |
| `بايجاد_وتيلس_ريبورت_LOGO_فيلينام` | `pygad.utils.report.LOGO_FILENAME` | ثابت |
| `بايجاد_وتيلس_نسجا_3_NSGA3_ASF_يبسيلون` | `pygad.utils.nsga3.NSGA3_ASF_EPSILON` | ثابت |
| `بايجاد_وتيلس_نسجا_3_NSGA3_ينتيرسيبت_NEAR_ZERO` | `pygad.utils.nsga3.NSGA3_INTERCEPT_NEAR_ZERO` | ثابت |
