# awesome-sveltekit

SvelteKit resources and an evaluation exercise.

**Developer preview · MIT**

## Reference shelf

- [svelte.dev/docs/kit/introduction](https://svelte.dev/docs/kit/introduction)
- [svelte.dev/docs/kit/form-actions](https://svelte.dev/docs/kit/form-actions)
- [svelte.dev/docs/kit/adapters](https://svelte.dev/docs/kit/adapters)
- [sveltejs/kit](https://github.com/sveltejs/kit)

## Practical comparison

Implement a progressively enhanced contact form. Disable scripts and confirm validation still returns entered fields.

Compare server actions with a separate JSON endpoint for this form.

Record both implementations, input fixtures, exact versions and observed results in a pull request. The [resource file](resources.json) is searchable with `python3 check.py keyword`. Checks validate local formatting and README coverage. External availability and versions need separate review.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
