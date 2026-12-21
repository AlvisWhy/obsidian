```python

df = transactions.
		withColumn('row_num', F.row_number()
		.over(Window.partitionBy('transaction_id')
		.orderBy(col('updated_at').desc(),col('record_id').desc())))
		.filter('row_num == 1').drop('row_num')


window_spec = (Window
				.partitionBy('customer_id')
				.orderBy(col('event_time').desc())
			)

df = risk_events.withColumn('row_num', row_number().over(window_spec))
				.filter('row_num=1')
				.join(customers, om='customer_id', how = 'left')
				.withColumn('risk_level', F.coalesce(F.col('risk_level'), F.lit('UNKNOWN')))
				.select(F.col(), F.col()...)

df = df.fillna({'risk_level': 'UNKNOWN'})



df = transactions
		.join(customers, on='customer_id', how='inner')
		.where("country='Netherlands'")
		.groupBy('country')
		.agg(
			F.count('*').alias('total_transactions'),
			F.sum('amount').alias('total_amount'),
			F.avg('amount').alias('avg_amount')
		).where('total_amount>300')
		.orderBy(col('total_amount').desc())

#filter pushdown
transactions
.join(
    customers.filter(F.col('country') == 'Netherlands'),
    on='customer_id',
    how='inner'
)


window_spec = (Window.partitionBy('customer_id')
					.orderBy('transaction_date')
					.rowsBetween(Window.unboundedPreceding, Window.currentRow)
			)

transactions.groupBy('customer_id', 'transaction_date')
			.agg(
				sum('amount').alias('daily_amount')
			)
			.withColumn('running_total'
			 ,F.col('daily_amount') + lag('total_amount', 1).over(window_spec))
			.select(
				F.col('customer_id'),
				F.col('transaction_date'),
				F.col('daily_amount'),
				F.col('running_total')
			)

 .withColumn(
        'running_total',
        F.sum('total_amount').over(window_spec)
    )
    
window_spec = (Window.partitionBy('country')
				.orderBy(col('total_amount').desc())
				)

df = transaction.groupby('customer_id', 'country')
			.agg(
				sum('amount').alias('total_amount')
			)
			.withColumn('rank', F.row_number().over(window_spec))
			.filter(col('rank') <= 2 )
			.select(
				F.col('country'),
				F.col('customer_id'),
				F.col('total_amount'),
				F.col('rank')
			)


# Null operations
incoming_valid = incoming_transactions.filter(
    F.col('transaction_id').isNotNull()
)

i = incoming_transactions.alias('i')
e = existing_transactions.alias('e')

new_transactions = (
    i.join(
        e,
        F.col('i.transaction_id').eqNullSafe(F.col('e.transaction_id')),
        'left_anti'
    )
    .select('i.*')
)

new_transactions = (
    i.join(
        e,
        F.col('i.transaction_id').eqNullSafe(F.col('e.transaction_id')),
        'left_anti'
    )
    .select('i.*')
)
```