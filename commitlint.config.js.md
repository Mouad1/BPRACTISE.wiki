module.exports = {
  extends: ['@commitlint/config-conventional'],
  parserPreset: {
    parserOpts: {
      // Simple pattern with two options:
      // 1. CPQ-[3-4 digit number]: [message] >> for tickets with references
      // 2. [COMMITTYPE]: [message] >> for commit types without ticket numbers
      headerPattern: /^(?:CPQ-(\d{3,4})|(FIX|DOC|TEST|CI|REFACTOR|UI|CONFIG)):\s(.+)$/,
      headerCorrespondence: ['type', 'typeValue', 'subject'],
    },
  },
  rules: {
    'header-min-length': [2, 'always', 15],
    'header-max-length': [2, 'always', 100],
    'type-enum': [0],
    'type-case': [0], // Disable the check for lowercase types
    'subject-empty': [2, 'never'], // Ensure subject is not empty
    'subject-case': [0],
    'type-empty': [0],
  },
};
