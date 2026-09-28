For fast exploratory runs:

```
celeri-solve my_model_config.json \
    --solve_type mcmc \
    --mcmc-chains 2 \
    --mcmc-tune 400 \
    --mcmc-draws 300 \
    --mcmc-target-accept 0.8 \
    --mcmc-seed 42 \
    --mcmc-drop-stalled-chains 1 \
    --description "exploratory: 2x(400+300)"
```